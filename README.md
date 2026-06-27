# Evaluación Parcial N°3: Despliegue de Redmine + PostgreSQL en Kubernetes (AWS EKS)

**Autor:** Francisco Flefil  
**Asignatura:** INY1105 - Infraestructura de Aplicaciones I (Duoc UC)  
**Caso:** Consultora PMOTrack

## 1. Descripción de la Arquitectura

La solución implementada consiste en una arquitectura de dos capas orquestada en Kubernetes sobre AWS EKS para la consultora PMOTrack. El entorno aísla la capa de persistencia (PostgreSQL) en una red interna utilizando un servicio `ClusterIP`, mientras que la capa de aplicación (Redmine) interactúa con la base de datos y expone su interfaz web hacia los usuarios externos mediante un servicio `NodePort`. Se incorpora además un sistema de almacenamiento persistente (`PersistentVolume` y `PersistentVolumeClaim`) acoplado a un nodo específico para garantizar la integridad de los datos. Para la alta disponibilidad del frontend, se configuró un `HorizontalPodAutoscaler` (HPA) que gestiona elásticamente el número de réplicas en función del consumo de CPU.

## 2. Decisiones Técnicas

* **Imágenes de Contenedores:** Se utilizaron las imágenes oficiales `postgres:16` y `redmine:5`.
* **Almacenamiento (Persistencia):** Se implementó un volumen `hostPath` montado en el disco local de uno de los nodos. Para asegurar que PostgreSQL siempre encuentre su volumen, se utilizó la propiedad `nodeName` en el Deployment.
* **Gestión de Secretos:** Las credenciales de la base de datos se desacoplaron utilizando un objeto `Secret` de tipo Opaque.
* **Tipos de Service:** PostgreSQL utiliza `ClusterIP` (puerto 5432) por seguridad interna. Redmine utiliza `NodePort` (puerto 30080) para acceso web.
* **Autoscaling (HPA):** Se habilitó Metrics Server y se configuró un HPA para Redmine (1 a 5 réplicas, umbral CPU 50%), declarando `resources.requests.cpu` en el Deployment.

## 3. Instrucciones de Despliegue

1. Clonar repositorio y preparar cluster:
   `bash commons/scripts/setup-cloudshell.sh`
   `bash commons/scripts/create-cluster.sh`
   `kubectl create namespace pmotrack`
2. Desplegar base de datos:
   `kubectl apply -f manifests/postgres-secret.yaml`
   `kubectl apply -f manifests/postgres-storage.yaml`
   `kubectl apply -f manifests/postgres-deployment.yaml`
3. Desplegar frontend:
   `kubectl apply -f manifests/redmine-deployment.yaml`
   `bash commons/scripts/open-nodeport.sh`
4. Configurar autoscaling:
   `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`
   `kubectl autoscale deployment redmine -n pmotrack --cpu-percent=50 --min=1 --max=5`
