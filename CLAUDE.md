# aws-eks-cluster

Hello-world container en EKS, corriendo 100% en Fargate (sin node pool EC2), expuesto vía AWS Load Balancer Controller con un certificado de ACM, imagen en un repo ECR dedicado. También aloja **Argo CD** (Helm, namespace `argocd`) — el controller GitOps que sincroniza [`k8s-apps`](https://github.com/jalcalaroot/k8s-apps) contra este cluster; ver README para el install completo.

## Decisiones de diseño

- **Sin node pool real, punto.** Fargate no corre `kube-proxy` ni el daemonset del VPC CNI — el networking de cada pod lo maneja AWS directo vía ENI trunking, así que no hace falta ningún nodo EC2 solo para hostear componentes de sistema. Este proyecto no tiene ningún recurso EC2/node pool.
- **CoreDNS necesita un parche manual post-apply** para correr en Fargate (`eks.amazonaws.com/compute-type: fargate`) — la EKS addon API no expone esto como `configuration_values`, así que queda documentado como paso de README.
- **El targeting a Fargate se decide en Terraform, no en el pod spec.** Un Fargate Profile (`eks.tf`) selecciona pods por namespace/labels — `k8s/deployment.yaml` no tiene ningún campo de node-targeting, a propósito.
- **Sin subnet dedicada para Fargate.** Usa las mismas subnets privadas que cualquier otro recurso de la VPC (`network_compute_subnet_ids`, copiadas de `aws-vpc`).
- **Pull de ECR sin secret manual.** El Fargate pod execution role ya incluye permiso de pull ECR vía `AmazonEKSFargatePodExecutionRolePolicy` — funciona solo, sin `imagePullSecrets`.
- **Certificado sin tocar Kubernetes.** El AWS Load Balancer Controller referencia el ARN de ACM directo por annotation (`alb.ingress.kubernetes.io/certificate-arn`) — ACM renueva solo mientras exista el registro de validación en Route 53, nunca pasa por un Kubernetes Secret.
- **Dos OIDC providers distintos, fácil de confundir.** El de GitHub Actions (`var.github_oidc_provider_arn`, creado en `jalcalaroot-aws-bootstrap`, para que CI se autentique contra AWS) y el del propio cluster EKS (`aws_iam_openid_connect_provider.cluster` en `eks.tf`, para IRSA — que pods dentro del cluster asuman roles IAM). Mismo protocolo, propósitos completamente distintos.
- **`target-type: ip` es obligatorio en el Ingress**, no opcional — sin instancia EC2 detrás del pod, el ALB no tiene un "instance target" al que apuntar (el default del controller). Si falta, el ALB Controller no crea target groups funcionales, sin error visible.
- **Access Entries (API) en vez de aws-auth ConfigMap.** `authentication_mode = "API"` + `aws_eks_access_entry`/`aws_eks_access_policy_association` dan acceso al humano y al rol de CI declarativamente en Terraform, sin depender de `kubectl` para bootstrapear el RBAC inicial.
- **El ALB Controller necesita `vpcId`/`region` explícitos en el Helm install.** Por defecto intenta auto-descubrir el VPC vía metadata de instancia EC2 (IMDS) - que no existe en Fargate (no hay instancia EC2 detrás del pod). Sin esto, crash-loops al arrancar con `failed to get VPC ID: ... ec2imds: GetMetadata, request canceled`. Encontrado en el primer deploy real (ver "Deploy real" abajo).
- **Todo namespace nuevo necesita su propio Fargate Profile, sin excepciones.** `argocd` no es distinto de `default` en esto - se agregó `aws_eks_fargate_profile.argocd` en `eks.tf` antes de instalar Argo, o los pods se hubieran quedado `Pending` para siempre. Documentado también del lado de `k8s-apps/CLAUDE.md` para cualquier app nueva que necesite namespace propio.
- **Argo CD corre con `server.insecure: true`.** El ALB ya termina TLS con el cert de ACM - si el backend de Argo también sirve HTTPS (su default), queda un mismatch/redirect loop. `insecure` hace que el pod sirva HTTP plano puertas adentro, mismo patrón que cualquier otra app detrás de este ALB.
- **Un ALB compartido entre apps, via `alb.ingress.kubernetes.io/group.name`.** `hello-world` y Argo CD comparten el mismo Application Load Balancer (grupo `eks-demo-apps`) en vez de uno cada uno - el listener HTTPS soporta varios certs por SNI, uno por host. Requiere que CADA Ingress del grupo tenga `spec.rules[].host` explícito - sin eso, una regla sin host matchea cualquier hostname que llegue, tapando las reglas de las otras apps del grupo (le pasó a `hello-world`: su Ingress original no tenía `host`, funcionaba bien solo, y hubiera roto el ruteo de Argo si no se corregía al agregarlo al grupo).
- **Agregar `group.name` a un Ingress existente cambia la identidad del ALB.** El ALB de grupo es un recurso distinto al ALB standalone que tenía `hello-world` antes - al aplicar el cambio, el ALB viejo se borra y aparece uno nuevo con DNS name distinto. **El registro Route 53 que apuntaba al ALB viejo queda huérfano/roto** hasta que se actualiza a mano al nuevo DNS name - pasó en la práctica, `eks.aws.jalcalaroot.com` dejó de resolver hasta corregir el CNAME.

## Gotcha externo: el VPC Endpoint de S3 puede romper el pull de imágenes (no es bug de este repo)

Si la VPC de red (`aws-vpc`) tiene el S3 Gateway Endpoint con una policy restrictiva tipo "same account only", **todo pull de imagen de cualquier pod en Fargate/ECS falla con 403** - los registros de contenedores (ECR, pero también Quay.io y probablemente otros) guardan las capas en buckets S3 propios, accedidos vía URL pre-firmada que no lleva el `aws:PrincipalAccount` del llamador de la forma que ese guardrail espera. Pasó dos veces en la práctica: primero con el pull de CoreDNS (bucket de ECR), después con el pull de Argo CD (`quay.io/argoproj/argocd`, un bucket de Quay.io completamente distinto) - confirmando que no es un problema de un registro puntual, sino del guardrail mismo siendo incompatible con correr workloads de contenedores en general.

**Fix real, en `aws-vpc` (`endpoints.tf`, `v0.6.3`)**: se sacó la policy restrictiva del S3 Gateway Endpoint por completo (whitelisting bucket por bucket no escala - ver `aws-vpc/CLAUDE.md` para el detalle, incluidos dos intentos previos que no alcanzaron: v0.6.1 solo cubría el bucket de ECR, y v0.6.2 pensó que remover el argumento `policy` alcanzaba pero no - `policy` es Optional+Computed, omitirlo no revierte nada ya aplicado). Si algún día se apunta este proyecto a una VPC con una versión de `aws-vpc` anterior a v0.6.3, va a fallar de la misma forma - no hay nada que hacer del lado de `aws-eks-cluster`, es responsabilidad de la versión del módulo de red.

## Costo

El control plane de EKS cuesta ~$0.10/hora (~$73/mes) **siempre**, tengas o no pods corriendo — no hay forma de evitarlo salvo destruir el cluster cuando no se use.

## No adiviné la IAM policy del ALB Controller

`AWSLoadBalancerControllerIAMPolicy` es grande (~20 statements) y cambia entre releases del controller — escribirla de memoria tenía riesgo real de quedar incompleta o desactualizada. En vez de eso, `alb_controller.tf` la carga vía `file()` desde `policies/aws-load-balancer-controller-iam-policy.json`, que el README instruye a descargar del repo oficial (`kubernetes-sigs/aws-load-balancer-controller`, versión pineada) antes de cada `init`/`plan`/`apply`. Ese archivo está gitignored — es un prerrequisito descargado en cada corrida (incluido en CI, ver más abajo), no un artefacto versionado que podría quedar desactualizado silenciosamente.

## CI IAM policy — verificada contra un apply real (2026-09-08)

Se verificó corriendo el pipeline de CI de verdad (push a `main` tras agregar Argo CD) en vez de solo razonar qué necesitaba - y encontró gaps reales que el borrador original no tenía:
- `eks:DescribeAccessEntry` estaba en `actions` pero el `resources` de `EksClusterLifecycle` no incluía ARNs de tipo `access-entry` - denegado por resource mismatch, no por accion faltante (gotcha sutil: tener la accion listada no alcanza si el resource scope no la cubre).
- Faltaban `acm:ListTagsForCertificate`, `ecr:ListTagsForResource`, `ec2:DescribeTags` (este último faltaba solo en `ci_agent`, `ci_plan` ya lo tenía) - los tres son llamadas que Terraform hace en el `refresh` de cada `plan`/`apply` para leer tags existentes, no algo que uno anticiparía leyendo solo qué recursos se crean.

Los gaps se corrigieron en `ci_identities.tf` a partir de los errores reales de cada run fallido (`gh run view --log`), uno por uno - mismo método que `iam.tf` del bootstrap (generar/ajustar contra el error real), aunque sin pasar por IAM Policy Autopilot. Costó 3 rondas: los primeros 4 gaps (arriba) en una, un quinto (`route53:GetHostedZone`, necesario para refrescar `aws_route53_record` ademas de `ListResourceRecordSets`) recién apareció una vez resueltos esos. Confirmar contra un futuro cambio grande de recursos (ej. otro namespace/Fargate Profile) que no aparezcan gaps nuevos del mismo tipo.

**Gotcha de bootstrap circular, no obvio**: el fix de una IAM policy que el propio `ci_agent` usa **no se puede aplicar corriendo el pipeline de CI otra vez** - el `terraform plan` de esa misma corrida necesita los permisos NUEVOS para poder hacer `refresh` de los recursos existentes, pero esos permisos nuevos recién existirían DESPUÉS de un `apply` exitoso que el pipeline nunca llega a correr. Cada uno de los 3 fixes de arriba se aplicó primero con `terraform apply -target=aws_iam_role_policy.ci_agent_permissions -target=aws_iam_role_policy.ci_plan_permissions` usando credenciales propias (`arn:aws:iam::<account-id>:user/virtual`, con permiso amplio), y recién ahí se reintentó el pipeline. Sin este paso manual, el pipeline queda atascado reintentando el mismo error para siempre por más commits que se le agreguen al policy document.

## IAM Policy Autopilot en el pipeline (2026-09-14) - cierra la deuda de arriba

`terraform-plan.yml` ahora corre [`jalcalaroot/gha-iam-policy-autopilot`](https://github.com/jalcalaroot/gha-iam-policy-autopilot) (composite action propio, compartido con cualquier otro repo de este account que provisione AWS con Terraform) contra el `terraform show -json` del plan real de cada PR. Es análisis estático puro - lee el plan, no toca la cuenta - y sube la policy baseline generada como artifact del workflow para comparar contra lo escrito a mano en este archivo.

No reemplaza el proceso de arriba (verificar contra un `apply` real sigue siendo la única forma de encontrar gaps de `refresh`/tags que el plan no anticipa, como `ec2:DescribeTags`) - lo complementa: Autopilot te dice qué necesita el plan para *crear* los recursos, el apply real te dice qué le falta para *mantenerlos* después. No falla el build ni compara nada solo todavía - es una revisión manual del artifact, por ahora.

## Checkov contra el plan, no solo el HCL (2026-09-15)

Segundo pase de Checkov via [`jalcalaroot/gha-checkov-plan-scan`](https://github.com/jalcalaroot/gha-checkov-plan-scan), sobre el mismo `plan.json` que ya se genera para Autopilot - resuelve valores (data sources, variables sin default) que un scan estático del HCL no ve. Corre en `soft-fail` a propósito: verificado a mano que `--repo-root-for-plan-enrichment` no respeta de forma confiable los `#checkov:skip` ya existentes (bug abierto de Checkov, no una config nuestra) - si fuera bloqueante, re-marcaría como nuevos los 2 skips ya aceptados en `ci_identities.tf`. Sube el SARIF como artifact para revisión manual, igual que Autopilot.

## Reglas custom de Checkov (2026-09-15)

El Checkov estático (bloqueante, el de arriba en el pipeline) ahora también carga [`jalcalaroot/johan-cloud-policies`](https://github.com/jalcalaroot/johan-cloud-policies) via `external_checks_dirs` - reglas propias de IAM que los ~1000 checks built-in no cubren (hoy: ningún `Action` wildcard en un `aws_iam_policy_document`). Verificado a mano contra este repo antes de conectarlo: 0 hallazgos, no rompe nada existente. Ese repo también tiene un check de "todo rol IAM necesita permission boundary" escrito y probado, pero deliberadamente en `draft/` (no cargado acá) porque falla contra los 6 roles reales de este repo - agregar boundaries de verdad es trabajo de infra, no algo para activar como bloqueante sin hacer eso primero.

## OIDC subject claim — resuelto

Repo creado el 2026-09-08 (`jalcalaroot/aws-eks-cluster`, id numérico propio, público). El sub claim en `ci_identities.tf` usa `repo:<org>@<org-id>/<repo>@<repo-id>:...` — confirmado ese mismo día vía `gh api repos/jalcalaroot/aws-eks-cluster/actions/oidc/customization/sub` (sub_claim_prefix personalizado de esta cuenta, no el immutable subject default). Si el repo se renombra en el futuro, este ID sigue siendo válido (es estable, la parte de texto no) pero **hay que volver a correr ese mismo `gh api` para confirmarlo** — no asumir que el ID no cambió solo porque el nombre visible cambió.

## Seguridad y CI

- **Pre-commit** (`.pre-commit-config.yaml`): gitleaks + `terraform_fmt` en cada commit local, antes de que un secreto llegue a salir de la máquina.
- **`gitleaks.yml`**: mismo scanning en CI (PR + push a `main`), por si alguien no tiene el hook instalado localmente.
- **`terraform-plan.yml`** (PR): `fmt -check`, `validate`, tflint (`tflint-ruleset-aws`), Checkov (bloqueante, `soft_fail: false`, sube SARIF a la pestaña Security del repo), `plan` comentado en el PR con warning si destruye/reemplaza recursos.
- **`terraform-apply.yml`** (push a `main`): `plan` + `apply` directo, sin schedule periódico — a diferencia de un certificado que necesita renovación manual, el cert de ACM (`acm.tf`) renueva solo mientras exista el registro de validación en Route 53.
- **Dependabot** (`.github/dependabot.yml`): actualiza versiones de providers Terraform y de las GitHub Actions usadas en los workflows, semanal.
- **Política de seguridad**: heredada del repo `.github` de la cuenta (reporte privado vía GitHub private vulnerability reporting, no issues públicos).

Ambos roles de CI (`ci_agent`/`ci_plan`) requieren estas GitHub Actions repository **variables** (no secrets, no son sensibles): `OWNER`, `NETWORK_COMPUTE_SUBNET_IDS` y `NETWORK_PUBLIC_SUBNET_IDS` (como JSON, ej. `["subnet-a","subnet-b"]`), `DNS_ZONE_ID`, `GH_REPO_SUBJECT_PREFIX`, `GH_OIDC_PROVIDER_ARN` (los dos alimentan `TF_VAR_github_repo_subject_prefix`/`TF_VAR_github_oidc_provider_arn`), y `AWS_ROLE_ARN_AGENT`/`AWS_ROLE_ARN_PLAN` (el `role-to-assume` de cada workflow).

## Backend

Mismo bucket S3 de tfstate que `jalcalaroot-aws-bootstrap` y `aws-vpc` (`jalcalaroot-tfstate-<account-id>`), key `eks-cluster/terraform.tfstate`, locking nativo S3 (`use_lockfile`, sin DynamoDB).

## Relación con el proyecto de red

Lee (valores copiados, sin `terraform_remote_state`): `network_compute_subnet_ids`, `network_public_subnet_ids` de `aws-vpc`; `github_oidc_provider_arn`, `dns_zone_id` de `jalcalaroot-aws-bootstrap`.

## Variable eliminada: `network_vpc_id`

Estaba declarada en `variables.tf` pero ningún recurso la usaba — tflint (`terraform_unused_declarations`) lo marcó al correr el linter localmente antes del primer commit de CI. Se eliminó en vez de dejarla como dead code (junto con sus referencias en los workflows y el README). Distinto del output `vpc_id` agregado después (ver abajo) — ese sí hace falta, para el Helm install del ALB Controller.

## Deploy real verificado (2026-09-08)

`terraform apply` completo (34 recursos) + Helm install del ALB Controller + build/push de la imagen + `kubectl apply` de los manifests, contra una VPC real (`jalcalaroot-dev`, redesplegada para esta prueba). Confirmado end-to-end: `https://eks.aws.jalcalaroot.com` responde `200`, contenido correcto, certificado ACM válido (`CN=eks.aws.jalcalaroot.com`, sin `-k`/skip-verify).

Dos problemas reales encontrados y corregidos en el camino (ninguno de los dos era un bug obvio antes de intentarlo):
1. El gotcha del S3 Gateway Endpoint (ver sección arriba) - tardó ~20 min en manifestarse porque `terraform apply` esperó ese tiempo a que el addon de CoreDNS sanara solo, sin lograrlo.
2. El gotcha de `vpcId`/`region` del ALB Controller en Fargate (ver Decisiones de diseño).

Ninguno de los dos estaba documentado de antemano en este repo - ambos son el tipo de cosa que solo aparece con un deploy real, no con `terraform plan`.

Nota aparte: aplicar el fix del S3 endpoint en la VPC real requirió `-target` en el `terraform apply` de `jalcalaroot-aws-bootstrap` - un `apply` sin `-target` ahí habría revertido los tags `kubernetes.io/cluster/*`/`kubernetes.io/role/elb` que este proyecto agrega a las subnets compartidas vía `aws_ec2_tag` (recurso de un state distinto al del módulo de VPC, por lo que el módulo los ve como drift y los "corrige" borrándolos). Si se vuelve a tocar `aws-vpc` en el futuro con este proyecto ya desplegado, hay que repetir ese cuidado o agregar `lifecycle.ignore_changes` sobre tags sensibles a extensión externa en el módulo mismo.

## Argo CD instalado (2026-09-08) - Fargate Profile + cert + ALB compartido

Segunda ronda de deploy real, agregando Argo CD sobre el cluster ya funcionando. Cambios en Terraform: `aws_eks_fargate_profile.argocd` (namespace nuevo, mismo patrón que `default`/`kube-system`), segundo cert ACM + validación DNS para `argocd.aws.jalcalaroot.com` (`acm.tf`, mismo patrón que el FQDN principal, resources separados no un `for_each` para no arriesgar el cert ya en uso). Instalado via Helm (`argo/argo-cd`, chart 10.8.2), no Terraform - mismo criterio que el ALB Controller.

Encontrado en el camino (además del gotcha de S3 de arriba, que se manifestó de nuevo acá con un bucket distinto):
- `hello-world`'s Ingress original no tenía `host:` - al meterlo en el mismo Ingress Group que Argo, hubo que agregárselo (ver Decisiones de diseño) para que no tape la regla de Argo.
- Agregar `group.name` a un Ingress ya desplegado **reemplaza el ALB** (identidad de recurso distinta) - el registro Route 53 de `hello-world` quedó apuntando al ALB viejo (ya borrado) hasta corregirlo a mano. Si se agrega una app más al grupo en el futuro, el ALB ya existe y no debería volver a pasar - pero vale la pena confirmar el DNS name del Ingress después de cualquier cambio de `group.name`, no asumir que sigue igual.

Verificado end-to-end: `https://argocd.aws.jalcalaroot.com` responde 200 (7 pods de Argo `1/1 Running`), `https://eks.aws.jalcalaroot.com` sigue funcionando en el mismo ALB compartido tras el fix del DNS.

## KEDA instalado (2026-09-12) - Fargate Profile propio, sin values file

Mismo criterio que Argo CD: Helm, no Terraform, con su propio Fargate Profile
(`aws_eks_fargate_profile.keda` en `eks.tf`, mismo patron que los demas profiles) porque namespace
nuevo = profile nuevo, sin excepciones.

A diferencia de Argo CD, **no hace falta ningun values file**. Verificado renderizando el chart real
(`kedacore/keda` 2.20.2) antes de asumirlo:
- Solo 3 Deployments (`keda-operator`, `keda-operator-metrics-apiserver`,
  `keda-admission-webhooks`), sin DaemonSet ni Job - Fargate no soporta DaemonSets, asi que esto
  importaba confirmarlo, no asumirlo.
- `hostNetwork: false` en los 3 - compatible con Fargate sin ajustes.
- El certificado del webhook de validacion lo genera y rota el propio `keda-operator` (tiene RBAC
  propio sobre el secret `kedaorg-certs`, `create`/`update`) - no depende de cert-manager, nada que
  instalar aparte ni mantener.
- Fargate no exige `requests == limits` (a diferencia de ACI en el lado Azure) - solo dimensiona el
  pod por `requests`, redondeando a la combinacion soportada mas cercana. Los defaults del chart
  (`requests: 100m/100Mi`, `limits: 1/1000Mi` por componente) ya son validos tal cual - mismo motivo
  por el que Argo CD tampoco necesito overrides de resources en este repo.
- No hay ningun endpoint HTTP publico que exponer (es un operator + un metrics-adapter para
  `external.metrics.k8s.io`, sin UI) - a diferencia de Argo CD, esto no toco `acm.tf` ni el Ingress
  Group compartido para nada.

Instalado como infraestructura base, sin ningun `ScaledObject`/`ScaledJob` configurado todavia - no
hay ninguna app con carga variable real corriendo hoy que justifique uno.

## Container Insights via ADOT (2026-09-13) - el addon estandar no sirve en Fargate puro

Se habia documentado antes (por error, ya corregido) que el cluster "se monitorea via Container
Insights (CloudWatch)" sin que existiera nada de eso - ver el commit que lo saco. Investigado en
serio esta vez, contra la doc oficial de AWS, antes de escribir nada:

**Por que el addon `amazon-cloudwatch-observability` (el camino estandar/recomendado por AWS hoy)
no aplica aca**: tanto su modo clasico como el nuevo "OTel Container Insights" dependen de scrapear
cAdvisor via el kubelet del nodo y de correr como DaemonSet (Node Exporter, Kube State Metrics) -
Fargate no expone kubelet directamente al pod y no soporta DaemonSets. No es una limitacion de
configuracion, es arquitectural: no hay nodo real detras del pod al que apuntar.

**La alternativa que AWS documenta especificamente para Fargate es un ADOT Collector** (AWS Distro
for OpenTelemetry) corriendo como `StatefulSet` (`k8s/container-insights.yaml`, namespace
`fargate-container-insights` con su propio Fargate Profile, mismo patron que argocd/keda). En vez
de kubelet directo, el collector llama a la API del cluster para que esta le haga de proxy hacia
`/metrics/cadvisor` en cada nodo Fargate (`nodes/proxy` en el ClusterRole) - mecanismo verificado
contra https://aws-otel.github.io/docs/getting-started/container-insights/eks-fargate, no adivinado.
El manifiesto de `k8s/container-insights.yaml` es el oficial de
[`aws-observability/aws-otel-collector`](https://github.com/aws-observability/aws-otel-collector/blob/main/deployment-template/eks/otel-fargate-container-insights.yaml)
copiado completo (no recortado - el pipeline calcula metricas a nivel container ademas de pod;
aunque solo las 8 `pod_*` se promueven a metrica real via `metric_declarations`, las de container
igual quedan en el log group como dato crudo EMF, asi que recortarlas hubiera sido una
simplificacion no verificada), con dos cambios: se agrego el `ServiceAccount` explicito con la
anotacion IRSA (el original asume que lo crea `eksctl create iamserviceaccount`; este repo no usa
eksctl) y se pineo la imagen a `v0.50.0` en vez de `:latest`.

**IRSA, no una policy custom**: el rol (`container_insights.tf`) usa la managed policy oficial de
AWS `CloudWatchAgentServerPolicy` en vez de escribir una policy acotada a mano - es literalmente lo
que AWS documenta para este setup especifico, sin necesidad de reinventarla.

**Esto es solo metricas, no logs de aplicacion.** El pipeline del collector es
`receivers: [prometheus] -> exporters: [awsemf]` - scrapea metricas de cadvisor, no stdout/stderr de
los pods. Los logs de hello-world/Argo CD/KEDA (`kubectl logs`) siguen sin llegar a ningun lado fuera
del cluster. Para eso, Fargate tiene un mecanismo separado (log router Fluent Bit integrado, via un
`ConfigMap` `aws-logging` en el namespace `aws-observability` -
https://docs.aws.amazon.com/eks/latest/userguide/fargate-logging.html) - **no implementado**, decision
explicita de alcance (el usuario pidio "Container Insights", no logging de apps), no un gap
descubierto despues.

Costo real: el collector es un pod fijo de 1 vCPU / 2Gi corriendo 24/7 (`requests == limits`, no
recortable sin arriesgar que se caigan scrapes) - un pod entero mas de infraestructura, no trivial al
lado de hello-world. Las metricas aparecen en CloudWatch bajo el namespace `ContainerInsights` y en
el log group `/aws/containerinsights/<cluster_name>/performance` (formato EMF, no legible
directamente - se consume desde el dashboard de Container Insights o via `PutMetricData`/queries, no
tail-eando el log group a mano).

## Consumidores

Ninguno — proyecto hoja, nada más lee sus outputs.

## Estado del pipeline de CI (2026-09-08)

Todo lo que sigue ya se hizo, dejado como registro de qué costó llegar a un pipeline que corre de verdad (no son pasos pendientes):

1. `policies/aws-load-balancer-controller-iam-policy.json` se descarga en cada corrida de CI (`mkdir -p policies` primero - el directorio no existe en un checkout limpio, gotcha real que rompió **todas** las corridas de CI desde que existe este repo hasta que se encontró, ver commit "Fix CI: mkdir policies/...").
2. Las GitHub Actions repository variables (`OWNER`, `NETWORK_COMPUTE_SUBNET_IDS`, `NETWORK_PUBLIC_SUBNET_IDS`, `DNS_ZONE_ID`) estaban documentadas como necesarias pero nunca se habían seteado - CI fallaba con variables Terraform vacías hasta que se corrigió (`gh variable set ...`).
3. La IAM policy de CI, verificada contra un apply real - ver sección arriba.

Contraejemplo útil para la próxima vez: **`terraform plan`/`apply` local con credenciales amplias nunca iba a encontrar ninguno de estos 3 problemas** - los tres solo existen en el entorno de CI (checkout limpio, variables de repo, rol de IAM acotado). "Funciona en mi máquina" no prueba que el pipeline funcione.

## Cluster destruido: el pipeline de CI queda roto hasta el redeploy (encontrado 2026-09-15)

`eks-cluster-ci-agent`/`eks-cluster-ci-plan` (ci_identities.tf) viven en el **mismo** Terraform state que el cluster. Cuando el cluster se destruye para no pagar de más mientras no está en uso (ver sección "Costo" arriba), esas dos identidades se destruyen con él - confirmado con `aws iam list-roles`, no queda ningún rol `eks-cluster-*` en la cuenta.

Consecuencia: **todo PR queda con el CI en rojo** hasta que alguien vuelva a desplegar - `sts:AssumeRoleWithWebIdentity` falla con "Not authorized" porque el rol que GitHub Actions intenta asumir no existe. Confirmado que esto no es un problema nuevo: los últimos PRs de Dependabot antes de este hallazgo ya fallaban igual, en el mismo paso.

Es una trampa de bootstrapping real, distinta del gotcha de `jalcalaroot-aws-bootstrap`/`jalcalaroot-azure-bootstrap` (esos repos SÍ pueden seguir corriendo CI con el cluster/red destruidos, porque sus identidades de CI viven en un state separado y persistente - el propio "bootstrap"). Acá no hay ese state separado: para poder volver a hacer `terraform plan` sobre este repo hace falta primero recrear el cluster (o al menos las identidades) con credenciales locales amplias, no con el pipeline.

No se resolvió todavía - queda documentado para la próxima vez que se redespliegue, no como bug a arreglar en código hoy.

**Actualización (2026-09-16)**: el cluster se redesplegó (`terraform apply` desde cero, red + EKS + Argo CD + KEDA), asi que `eks-cluster-ci-agent`/`eks-cluster-ci-plan` volvieron a existir - el CI de este repo deberia estar verde de nuevo. Sigue siendo la misma trampa de bootstrapping de fondo: si el cluster se vuelve a destruir para no pagar de más, el CI vuelve a quedar roto hasta el próximo redeploy manual con credenciales locales.

## Identidades de CI en state propio (fix real, 2026-09-28)

Fix de la trampa de arriba: `ci_agent`/`ci_plan` (`aws_iam_role` + sus `aws_iam_role_policy`) se movieron a un root de Terraform separado, [`./ci`](./ci) - state propio (`eks-cluster-ci/terraform.tfstate`, mismo bucket S3). Este proyecto puede destruirse y recrearse cuantas veces haga falta sin que las identidades de CI se vean afectadas.

A diferencia de Azure (donde el `client_id` es un GUID nuevo cada vez que se recrea la identidad), el ARN de un IAM Role es determinista por nombre (`arn:aws:iam::<account>:role/eks-cluster-ci-agent`) - **`AWS_ROLE_ARN_AGENT`/`AWS_ROLE_ARN_PLAN` (GitHub variables) no necesitaron cambiar**, siguen apuntando al mismo ARN de siempre, ahora simplemente respaldado por un rol que no se destruye.

`ci_identities.tf` (en el root principal) ya no crea `ci_agent`/`ci_plan` - los pocos recursos que aun viven aca (`data "aws_iam_role" "ci_agent"`, `data "aws_caller_identity" "current"`) existen solo porque `eks.tf` necesita el ARN del agent para su `aws_eks_access_entry` (RBAC dentro del cluster, que si se destruye/recrea con el ciclo de vida de este root - eso no se movio). Nada mas del root principal referenciaba estos roles directamente: todas las policies de `ci_agent`/`ci_plan` ya usaban ARNs armados por convencion de nombre (`${var.cluster_name}-*`) en vez de referencias directas a recursos de Terraform, asi que la migracion fue mucho mas simple que en Azure (ver `azure-aks-cluster`/`azure-container-apps`, que si necesitaron reemplazar referencias de recurso por `data` sources para las RBAC grants).

**Aplicar `./ci` es un paso manual**, igual que el primer `apply` de cualquier proyecto nuevo - no corre en ningun workflow de CI. Verificado con un `terraform plan` real: 4 to add, aplicado limpio.

Mismo fix aplicado en paralelo a `azure-aks-cluster` y `azure-container-apps` (mismo problema, mismo diagnostico). `jalcalaroot-aws-bootstrap` no lo necesita - sus identidades ya viven en un repo que en si mismo nunca se destruye.

## metrics-server no viene por defecto en EKS, y Fargate reserva el puerto 10250 (2026-09-16)

Necesario para que el trigger `cpu` de KEDA (usado en [`k8s-apps`](https://github.com/jalcalaroot/k8s-apps)) tenga datos reales en vez de `<unknown>`. Instalarlo con el manifiesto oficial tal cual (`components.yaml`) falla en dos pasos, ambos confirmados contra el error real, no adivinados:

1. El kubelet virtual de Fargate expone un certificado self-signed valido solo para `127.0.0.1` - cualquier IP real de pod da `x509: certificate is valid for 127.0.0.1, not <ip>`. Fix: `--kubelet-insecure-tls`.
2. Con eso solo, el siguiente error es `403 Forbidden` al scrapear el nodo - **no es un problema de RBAC**, es que Fargate reserva el puerto `10250` para su propio uso interno (confirmado contra la doc oficial de AWS, seccion "Considerations" de la guía de metrics-server). Fix real: mover el `--secure-port` propio de metrics-server a `10251` (el Service sigue funcionando solo, su `targetPort` es por nombre `https`, no por número) - metrics-server sigue usando el 10250 para *scrapear* otros nodos, solo su propio puerto de serving cambia.

Ver `k8s-apps/README.md` seccion "Prerequisites" para los comandos exactos.

## Las 3 apps demo de k8s-apps ahora tienen URL publica (2026-09-16)

`acm.tf` gano un tercer bloque (`aws_acm_certificate.demo_apps`, `for_each` sobre `podinfo`/`game-2048`/`uptime-kuma`) - mismo patron que hello-world/argocd, pero con `for_each` en vez de un recurso explicito por app, para no tocar los dos bloques existentes. Comparten el mismo ALB (`group.name: eks-demo-apps`) via SNI - un cert mas en el mismo listener HTTPS, no un ALB nuevo.

**Dependencia con `k8s-apps` por hostname, no por ARN** (desde 2026-10-21): los `Ingress` de `k8s-apps` (`apps/<app>/overlays/eks/ingress.yaml`) ya no llevan la annotation `alb.ingress.kubernetes.io/certificate-arn` - declaran el host en `spec.tls` y el AWS Load Balancer Controller descubre solo el certificado ACM que lo cubre. Asi `k8s-apps` (publico) no expone el account ID, y si el cert de una app se recrea no hay que tocar nada alla mientras siga cubriendo el mismo host. El output `demo_apps_acm_certificate_arns` queda solo como referencia/debug.

El registro DNS real (CNAME hacia el ALB, no A/alias) se creo a mano via `aws route53 change-resource-record-sets`, mismo criterio no-Terraform que `fqdn`/`argocd_fqdn` ya documentan arriba - Terraform gestiona la validacion del certificado (que si depende del zone ID), no el registro final que apunta al humano al ALB.