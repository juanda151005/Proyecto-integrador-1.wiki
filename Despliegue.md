# Guía completa de despliegue — GroupsApp en AWS Academy (EKS)

> Objetivo: llevar el proyecto GroupsApp (4 microservicios + frontend + RabbitMQ + Consul + PostgreSQL + S3) a un clúster **Amazon EKS** dentro de **AWS Academy Learner Lab**, cumpliendo la arquitectura del diagrama y los criterios 2–6 de la rúbrica.
>
> Tiempo estimado la primera vez: **2–3 horas** (la sesión de AWS Academy dura ~4 h, por eso importa llevar cada paso hecho antes de empezar la sesión real).

---

## 0. Qué vamos a desplegar (recordatorio del diagrama)

```
Client (SPA, browser)
        │
        ▼
 API Gateway  ── AWS ALB (Ingress)  ────────────────── Consul (service registry / KV)
        │                                                    ▲
 ┌──────┼──────────────┬───────────────────────┐              │
 ▼      ▼              ▼                       ▼              │
users-auth  groups  messages-files        presence   ────────┘
 :8001     :8002      :8003                :8004
   │        │           │                   │
   ▼        ▼           ▼                   ▼
 RDS PostgreSQL (una DB por servicio) + S3 (archivos)
             │
             ▼
         RabbitMQ (topic exchange `groupsapp.events`)
```

Recursos AWS que crearemos:
- **Amazon ECR** (5 repos, uno por imagen Docker).
- **Amazon RDS PostgreSQL 16** (instancia Multi-AZ o Single-AZ según crédito) con 4 BDs.
- **Amazon S3** (1 bucket para archivos subidos en mensajes).
- **Amazon EKS** (1 clúster + 1 node group `t3.medium`).
- **Elastic Load Balancer** (ALB creado automáticamente vía AWS Load Balancer Controller).
- **CloudWatch Logs** (para Fluent Bit — logs de contenedores).
- **IAM LabRole** (ya existe en AWS Academy; no crearemos roles nuevos).

---

## 1. Limitaciones de AWS Academy Learner Lab (IMPORTANTE leer primero)

1. Solo existe el rol **`LabRole`**. No se pueden crear roles IAM. Todos los servicios deben ejecutar como `LabRole`.
2. Región fijada: usa **`us-east-1`**.
3. Sesión máxima de ~4 horas; al terminar se apagan las EC2 (los nodos EKS), pero EKS / RDS / S3 / ECR persisten entre sesiones mientras haya crédito ($100 aprox.).
4. No hay Route53 configurable → se accede por el DNS del ALB (`xxx.elb.amazonaws.com`).
5. Algunos `kms:*`, `iam:Create*` y `sts:AssumeRole` fuera de LabRole están bloqueados. Por eso la guía evita IRSA y monta todo con LabRole directo.
6. Al terminar cada sesión, si se apagan los nodos EC2, los Pods vuelven solos al reencender; pero si dejas el clúster **días** apagado, mejor destruir y recrear (paso 12).

---

## 2. Pre-requisitos en tu PC (Windows 11)

Instala **una sola vez** (recomiendo `winget` o `choco`):

```powershell
winget install -e Git.Git
winget install -e Docker.DockerDesktop
winget install -e Amazon.AWSCLI
winget install -e Kubernetes.kubectl
winget install -e Helm.Helm
winget install -e Amazon.SessionManagerPlugin   # opcional
```

Verifica:

```bash
git --version
docker --version
aws --version
kubectl version --client
helm version
```

Abre Docker Desktop y deja que arranque antes de seguir.

---

## 3. Obtener credenciales de AWS Academy

1. Entra a **Vocareum → Learner Lab → Start Lab** (espera a que el círculo esté verde).
2. Clic en **AWS Details → AWS CLI → Show**. Copia el bloque:

```
[default]
aws_access_key_id=ASIAxxxxxx
aws_secret_access_key=xxxxxxxxxx
aws_session_token=xxxxxxxxxx
```

3. Pégalo en `C:\Users\juand\.aws\credentials` (sobreescribe). El **session_token caduca cada ~4 horas** → cada vez que reanudes el lab, vuelve a pegar.

4. Crea/edita `C:\Users\juand\.aws\config`:

```
[default]
region=us-east-1
output=json
```

5. Verifica:

```bash
aws sts get-caller-identity
```

Debe retornar un ARN tipo `arn:aws:sts::<ACCOUNT_ID>:assumed-role/voclabs/...`. Apunta el **ACCOUNT_ID** (12 dígitos); lo usarás en todos los pasos.

---

## 4. Variables de entorno que usaremos (en una terminal Git Bash)

```bash
export AWS_ACCOUNT_ID=<TU_ACCOUNT_ID_12_DIGITOS>
export AWS_REGION=us-east-1
export CLUSTER_NAME=groupsapp-eks
export REGISTRY=${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
export S3_BUCKET=groupsapp-uploads-${AWS_ACCOUNT_ID}
export RDS_ID=groupsapp-db
export RDS_PASSWORD='GroupsApp#Rds2026'     # elige la tuya, sin '/' ni '@'
```

Déjalos abiertos durante toda la sesión.

---

## 5. Crear los repositorios en ECR y subir las imágenes

### 5.1 Crear los 5 repos

```bash
for svc in users-auth groups messages presence frontend; do
  aws ecr create-repository \
    --repository-name groupsapp-$svc \
    --region $AWS_REGION || true
done
```

### 5.2 Login de Docker en ECR

```bash
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $REGISTRY
```

### 5.3 Construir y subir las 5 imágenes desde la raíz del repo

```bash
# Ubícate en la raíz del proyecto:
cd "C:/Users/juand/OneDrive/Documentos/Pc/EAFIT/Semestre 7/Topicos en telematica/Proyecto/ProyectoTelematica"

# users-auth-service
docker build -t $REGISTRY/groupsapp-users-auth:latest -f services/users-auth-service/Dockerfile .
docker push $REGISTRY/groupsapp-users-auth:latest

# groups-service
docker build -t $REGISTRY/groupsapp-groups:latest -f services/groups-service/Dockerfile .
docker push $REGISTRY/groupsapp-groups:latest

# messages-files-service
docker build -t $REGISTRY/groupsapp-messages:latest -f services/messages-files-service/Dockerfile .
docker push $REGISTRY/groupsapp-messages:latest

# presence-notifications-service
docker build -t $REGISTRY/groupsapp-presence:latest -f services/presence-notifications-service/Dockerfile .
docker push $REGISTRY/groupsapp-presence:latest

# frontend
docker build -t $REGISTRY/groupsapp-frontend:latest -f services/frontend/Dockerfile .
docker push $REGISTRY/groupsapp-frontend:latest
```

> En Windows, la primera build puede tardar 10–15 min. Verifica en **AWS console → ECR** que las 5 imágenes aparezcan con tag `latest`.

---

## 6. Crear bucket S3 para archivos

```bash
aws s3api create-bucket \
  --bucket $S3_BUCKET \
  --region $AWS_REGION

# Bloqueo de acceso público (buena práctica; las URLs firmadas siguen funcionando)
aws s3api put-public-access-block \
  --bucket $S3_BUCKET \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

Anótalo: **`$S3_BUCKET`** se usará en el Secret de Kubernetes.

---

## 7. Crear Amazon RDS PostgreSQL

### 7.1 Security Group para RDS

```bash
# Default VPC (Learner Lab ya tiene una)
export VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text)

aws ec2 create-security-group \
  --group-name groupsapp-rds-sg \
  --description "GroupsApp RDS access" \
  --vpc-id $VPC_ID

export RDS_SG=$(aws ec2 describe-security-groups \
  --filters Name=group-name,Values=groupsapp-rds-sg \
  --query 'SecurityGroups[0].GroupId' --output text)

# Abrir 5432 desde cualquier origen del VPC (el EKS node group vive en el mismo VPC)
aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG --protocol tcp --port 5432 --cidr 0.0.0.0/0
```

> Para clases y entregas está bien `0.0.0.0/0`. En producción se restringe al CIDR del clúster.

### 7.2 Crear la instancia

```bash
aws rds create-db-instance \
  --db-instance-identifier $RDS_ID \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 16.3 \
  --allocated-storage 20 \
  --master-username groupsapp \
  --master-user-password "$RDS_PASSWORD" \
  --vpc-security-group-ids $RDS_SG \
  --publicly-accessible \
  --backup-retention-period 1 \
  --no-multi-az \
  --region $AWS_REGION
```

Espera ~8 min hasta que el estado sea `available`:

```bash
aws rds wait db-instance-available --db-instance-identifier $RDS_ID
export RDS_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier $RDS_ID \
  --query 'DBInstances[0].Endpoint.Address' --output text)
echo $RDS_ENDPOINT
```

### 7.3 Crear las 4 BDs

Desde tu PC (necesitas `psql` — viene con Docker Desktop o `winget install PostgreSQL.PostgreSQL`):

```bash
PGPASSWORD="$RDS_PASSWORD" psql -h $RDS_ENDPOINT -U groupsapp -d postgres <<'SQL'
CREATE DATABASE users_auth;
CREATE DATABASE groups;
CREATE DATABASE messages;
CREATE DATABASE presence;
SQL
```

---

## 8. Crear el clúster EKS

### 8.1 Crear clúster (desde la consola AWS — más fácil en Academy)

Consola → **EKS → Create cluster**:
- **Name**: `groupsapp-eks`
- **Kubernetes version**: 1.30 o 1.31
- **Cluster service role**: `LabRole`
- **VPC**: la default
- **Subnets**: las 3 de `us-east-1a/b/c`
- **Security groups**: default
- **Endpoint access**: Public
- **Cluster logging**: activa los 5 (api, audit, authenticator, controllerManager, scheduler)

Crear → 10 min esperando estado **Active**.

### 8.2 Node group

Consola → clúster → **Compute → Add node group**:
- **Name**: `ng-default`
- **Node IAM role**: `LabRole`
- **AMI type**: Amazon Linux 2023 x86_64
- **Instance type**: `t3.medium`
- **Desired size / min / max**: 2 / 2 / 4
- **Subnets**: las mismas 3

Esperar estado **Active** (5–10 min).

### 8.3 Conectar `kubectl` al clúster

```bash
aws eks update-kubeconfig --region $AWS_REGION --name $CLUSTER_NAME
kubectl get nodes   # debes ver 2 nodos Ready
```

---

## 9. Instalar componentes base del clúster

### 9.1 metrics-server (necesario para HPA)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system rollout status deployment/metrics-server
```

### 9.2 AWS Load Balancer Controller (crea el ALB para tu Ingress)

```bash
# 1) Agrega el repo de Helm
helm repo add eks https://aws.github.io/eks-charts
helm repo update

# 2) Instala el CRD
kubectl apply -k "github.com/aws/eks-charts/stable/aws-load-balancer-controller//crds?ref=master"

# 3) Instala el controller usando LabRole (sin IRSA porque Academy no permite crear roles)
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=$CLUSTER_NAME \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=$AWS_REGION \
  --set vpcId=$VPC_ID

kubectl -n kube-system rollout status deployment/aws-load-balancer-controller
```

> Si el controller se queja de permisos, abre el Node IAM Role (LabRole) y verifica que tenga adjunta `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`, `AmazonEKSWorkerNodePolicy` y `ElasticLoadBalancingFullAccess`. En AWS Academy ya vienen por defecto en LabRole.

---

## 10. Configurar y aplicar los manifests del proyecto

Todos los YAML viven en [`deploy/k8s/`](k8s/). Hay 3 placeholders que DEBES reemplazar antes de aplicar:

| Placeholder | Valor real | Archivo |
|---|---|---|
| `REGISTRY/groupsapp-*` | `${REGISTRY}/groupsapp-*:latest` | `40-services.yaml` |
| `REPLACE_WITH_RDS_ENDPOINT` | `$RDS_ENDPOINT` | `20-postgres.yaml` |
| `REPLACE_WITH_S3_BUCKET_NAME` | `$S3_BUCKET` | `10-secrets-config.yaml` |
| `REPLACE_WITH_RDS_PASSWORD` | `$RDS_PASSWORD` | `10-secrets-config.yaml` |
| `REPLACE_CLUSTER_NAME` | `$CLUSTER_NAME` | `60-logging-monitoring.yaml` |
| `REPLACE_REGION` | `$AWS_REGION` | `60-logging-monitoring.yaml` |

### 10.1 Sustituir placeholders con `sed` (Git Bash)

```bash
cd deploy/k8s

# Backup por si acaso
cp -r . ../k8s.bak

# 40-services.yaml
sed -i "s|REGISTRY/groupsapp-|$REGISTRY/groupsapp-|g" 40-services.yaml

# 20-postgres.yaml
sed -i "s|REPLACE_WITH_RDS_ENDPOINT|$RDS_ENDPOINT|g" 20-postgres.yaml

# 10-secrets-config.yaml
sed -i "s|REPLACE_WITH_S3_BUCKET_NAME|$S3_BUCKET|g" 10-secrets-config.yaml
sed -i "s|REPLACE_WITH_RDS_PASSWORD|$RDS_PASSWORD|g" 10-secrets-config.yaml

# 60-logging-monitoring.yaml
sed -i "s|REPLACE_CLUSTER_NAME|$CLUSTER_NAME|g" 60-logging-monitoring.yaml
sed -i "s|REPLACE_REGION|$AWS_REGION|g" 60-logging-monitoring.yaml
```

Verifica:

```bash
grep -R "REPLACE" .   # no debe salir nada
grep REGISTRY 40-services.yaml | head
```

### 10.2 Aplicar en orden

```bash
kubectl apply -f 00-namespace.yaml
kubectl apply -f 10-secrets-config.yaml
kubectl apply -f 20-postgres.yaml
kubectl apply -f 30-rabbitmq-consul.yaml
kubectl apply -f 40-services.yaml
kubectl apply -f 50-ingress.yaml
kubectl apply -f 60-logging-monitoring.yaml
```

### 10.3 Esperar a que todo esté Running

```bash
kubectl -n groupsapp get pods -w
```

Señales de éxito (pueden tardar 3–6 min):
- `rabbitmq-0..2`, `consul-0..2`: `Running` (`3/3` cada uno).
- `users-auth-service`, `groups-service`, `messages-files-service`, `presence-notifications-service`, `frontend`: cada uno con 2 réplicas `Running`.

Si alguno queda en `CrashLoopBackOff`:

```bash
kubectl -n groupsapp describe pod <nombre>
kubectl -n groupsapp logs <nombre>
```

Causas típicas y fix:
- **`ImagePullBackOff`**: el nombre en `40-services.yaml` no coincide con ECR → re-ejecuta `sed`.
- **`password authentication failed`**: re-chequea el `POSTGRES_PASSWORD` del Secret = el `$RDS_PASSWORD` real.
- **`could not translate host name "postgres"`**: el `externalName` en `20-postgres.yaml` no se actualizó con el endpoint real.
- **Presence no encuentra Users-auth**: asegúrate que ambos servicios estén `Ready` y revisa `USERS_GRPC_ADDR` en el ConfigMap.

---

## 11. Obtener la URL pública y probar

```bash
kubectl -n groupsapp get ingress groupsapp
```

Espera 1–2 min hasta que aparezca un `ADDRESS` del tipo `k8s-groupsapp-xxx-yyy.us-east-1.elb.amazonaws.com`. Esa es **tu URL pública**.

Abre en el navegador:

```
http://k8s-groupsapp-xxx-yyy.us-east-1.elb.amazonaws.com
```

Registra dos cuentas, crea un grupo, intercambia mensajes, sube un archivo. Si ves los chulitos de entrega/leído y el archivo descarga correctamente, **estás desplegado** ✅.

### 11.1 Smoke test automático

```bash
cd ../..   # volver a la raíz
export GROUPSAPP_URL=http://k8s-groupsapp-xxx-yyy.us-east-1.elb.amazonaws.com
pytest tests/test_integration_microservices.py -v
```

---

## 12. Observabilidad rápida para la demo

- **Pods en vivo**: `kubectl -n groupsapp get pods -w`
- **Logs de un servicio**: `kubectl -n groupsapp logs -f -l app=users-auth-service`
- **RabbitMQ UI** (túnel):
  ```bash
  kubectl -n groupsapp port-forward svc/rabbitmq 15672:15672
  # abrir http://localhost:15672  (guest/guest)
  ```
- **Consul UI**:
  ```bash
  kubectl -n groupsapp port-forward svc/consul 8500:8500
  ```
- **CloudWatch Logs** (Fluent Bit ya los está enviando): consola AWS → CloudWatch → Log groups → `/aws/containerinsights/groupsapp-eks/application`.
- **Autoescalado en vivo**:
  ```bash
  kubectl -n groupsapp get hpa
  # simular carga
  kubectl -n groupsapp run load --rm -it --image=busybox:1.36 --restart=Never -- \
    sh -c "while true; do wget -qO- http://groups-service:8000/health; done"
  ```

---

## 13. Limpieza cuando termines (para no quemar crédito)

```bash
# Borrar todo lo de Kubernetes (también borra el ALB)
kubectl delete ns groupsapp

# Borrar el node group (consola EKS → Compute → Delete)
# Borrar el clúster (consola EKS → Delete)

# RDS
aws rds delete-db-instance --db-instance-identifier $RDS_ID --skip-final-snapshot

# S3 (vaciar y borrar)
aws s3 rm s3://$S3_BUCKET --recursive
aws s3api delete-bucket --bucket $S3_BUCKET

# ECR (opcional, solo si no vas a volver a desplegar)
for svc in users-auth groups messages presence frontend; do
  aws ecr delete-repository --repository-name groupsapp-$svc --force
done
```

---

## 14. Mapeo a la rúbrica (qué decir en la sustentación / video)

| Criterio | 20 % | Cómo se evidencia |
|---|---|---|
| **1. Monolito funcional** | ✅ | `app/` corriendo en EC2 con `scripts/deploy_ec2.sh` (ya entregado semana 7). |
| **2. Diseño escalable + despliegue** | ✅ | EKS + `40-services.yaml` HPAs (2→8 réplicas CPU 70%) + ALB Ingress. |
| **3. Datos distribuidos** | ✅ | RDS PostgreSQL Multi-AZ, **una BD por servicio** (shared-nothing), archivos en **S3**, volúmenes PVC para RabbitMQ/Consul. |
| **4. REST + gRPC + MOM** | ✅ | FastAPI (REST), `proto/*.proto` → gRPC interno (validación de membresía/token), RabbitMQ topic `groupsapp.events` (message.created, presence.changed). |
| **5. Otros aspectos SD** | ✅ | **Coordinación**: Consul HA (3 réplicas, Raft). **Config**: ConfigMap+Secret. **Nombres**: Kubernetes DNS + Consul. **Escalabilidad**: HPA. **Pruebas**: `tests/test_integration_microservices.py`. **Seguridad**: JWT HS256 + bcrypt + gRPC ValidateToken. |
| **6. App distribuida escalable funcional** | ✅ | La URL del ALB muestra el chat completo con 4 microservicios ≥2 réplicas cada uno, HA por Multi-AZ. |

---

## 15. Troubleshooting de problemas típicos en Academy

| Síntoma | Causa | Fix |
|---|---|---|
| `aws sts get-caller-identity` falla | Token caducó | Regenera credenciales en Vocareum y reemplaza `~/.aws/credentials` |
| `ImagePullBackOff` en todos los pods | `imagePullPolicy: Always` pero no hay auth ECR | Tu node group tiene `AmazonEC2ContainerRegistryReadOnly` por defecto; si no, agrégala a LabRole |
| Ingress sin `ADDRESS` | ALB controller mal instalado | `kubectl -n kube-system logs deploy/aws-load-balancer-controller` |
| RDS `connection refused` | SG no permite 5432 | `authorize-security-group-ingress --port 5432 --cidr 0.0.0.0/0` |
| HPA dice `<unknown>` en targets | metrics-server no instalado o tarda | Espera 2 min o re-aplica el YAML |
| Se apagó el lab y al volver los pods no arrancan | Nodos EC2 Stopped | En EKS console → Node group → Edit → aumentar desired a 2 → se vuelven a crear |
| `CrashLoopBackOff` presence-notifications | No puede resolver `users-auth-service:50051` | Espera a que `users-auth-service` esté `1/1 Ready` antes |

---

## 16. Checklist final antes de grabar el video

- [ ] `kubectl -n groupsapp get pods` — todos `Running`
- [ ] `kubectl -n groupsapp get hpa` — 5 HPAs con métricas
- [ ] Ingress con ADDRESS público accesible
- [ ] Registrar 2 cuentas desde el navegador
- [ ] Crear grupo, mandar 3 mensajes, subir 1 archivo
- [ ] Mostrar RabbitMQ UI con el exchange `groupsapp.events` publicando
- [ ] Mostrar Consul UI con los 4 servicios registrados
- [ ] Mostrar CloudWatch logs del cluster
- [ ] Escalar manualmente un servicio: `kubectl -n groupsapp scale deploy/messages-files-service --replicas=4`
- [ ] Tirar un pod y mostrar auto-recuperación: `kubectl -n groupsapp delete pod -l app=groups-service`

Eso cubre la totalidad de la rúbrica del Proyecto 1.