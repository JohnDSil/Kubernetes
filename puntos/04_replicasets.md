# 4. ReplicaSets

Un **ReplicaSet** garantiza que un número determinado de réplicas idénticas de un Pod estén ejecutándose en todo momento. Si un Pod falla o se elimina, el ReplicaSet crea uno nuevo automáticamente para mantener el estado deseado.

## 4.1 Definición y gestión de un ReplicaSet (`replicaset-nginx`)

Ejemplo de manifiesto en [nginx-rs.yaml](../ficheros/nginx-rs.yaml):

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - image: nginx
          name: contenedor-nginx
```

| Campo | Descripción |
| --- | --- |
| `replicas` | Número de Pods idénticos que debe mantener activos el ReplicaSet. |
| `selector.matchLabels` | Etiquetas que identifican los Pods gestionados por el ReplicaSet. |
| `template` | Plantilla utilizada para crear los nuevos Pods cuando faltan réplicas. |

### Creación, comprobación y redirección de puertos

Aplicamos el manifiesto, listamos los recursos creados y redirigimos el puerto local `8002` al puerto `80` de uno de los Pods:

```bash
kubectl apply -f ../ficheros/nginx-rs.yaml
kubectl get all
kubectl port-forward pods/replicaset-nginx-cfwc2 8002:80
```

![Creación del ReplicaSet replicaset-nginx, listado de recursos y port-forward](../img/4.1.png)

### Inspección del ReplicaSet

Consultamos la configuración, estado de las réplicas y eventos del ReplicaSet con `kubectl describe`:

```bash
kubectl describe replicasets.apps/replicaset-nginx
```

![Detalles y eventos de replicaset-nginx con kubectl describe](../img/4.2.png)

### Comprobación de la autorrecuperación

Al eliminar manualmente uno de los Pods (`replicaset-nginx-cfwc2`), el controlador del ReplicaSet detecta que falta una réplica y crea inmediatamente un nuevo Pod (`replicaset-nginx-tnk5s`) para mantener las 2 réplicas configuradas:

```bash
kubectl get all
kubectl delete pod/replicaset-nginx-cfwc2
kubectl get all
```

![Eliminación de un Pod y recreación automática por el ReplicaSet](../img/4.3.png)

### Escalado del ReplicaSet

Podemos aumentar el número de réplicas de forma imperativa con `kubectl scale`. Primero escalamos a 5 réplicas:

```bash
kubectl scale replicaset.apps/replicaset-nginx --replicas=5
kubectl get all
```

![Escalado de replicaset-nginx a 5 réplicas](../img/4.4.png)

A continuación escalamos hasta 20 réplicas y comprobamos cómo Kubernetes crea progresivamente los nuevos Pods (`ContainerCreating` → `Running`):

```bash
kubectl scale replicaset.apps/replicaset-nginx --replicas=20
kubectl get all
```

![Escalado de replicaset-nginx a 20 réplicas](../img/4.5.png)

## 4.2 Tarea 4.2: ReplicaSet `replicaset-elbarto` con `iesgn/test_web:latest`

En esta práctica creamos un nuevo manifiesto de ReplicaSet con 3 réplicas de la imagen `iesgn/test_web:latest`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-elbarto
spec:
  replicas: 3
  selector:
    matchLabels:
      app: iesgn
  template:
    metadata:
      labels:
        app: iesgn
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-elbarto
```

![Manifiesto YAML del ReplicaSet replicaset-elbarto](../img/4.6.1.png)

### Despliegue y verificación

Aplicamos el manifiesto y comprobamos que se han levantado los 3 Pods correctamente:

```bash
kubectl apply -f nginx-rs.yaml
kubectl get all
```

![Despliegue de replicaset-elbarto y comprobación de las 3 réplicas](../img/4.6.png)

Mediante redirección de puertos (`kubectl port-forward` al puerto local `8002`), accedemos desde el navegador a `http://localhost:8002` y verificamos que la aplicación web responde correctamente:

![Acceso web a iesgn/test_web:latest desde localhost:8002](../img/4.7.png)

### Autorrecuperación de réplicas

Eliminamos uno de los Pods (`pod/replicaset-elbarto-9ptdl`) y comprobamos con `kubectl get all` que el ReplicaSet genera automáticamente un reemplazo (`pod/replicaset-elbarto-zft4h`) manteniendo las 3 réplicas activas:

```bash
kubectl delete pod/replicaset-elbarto-9ptdl
kubectl get all
```

![Eliminación de un Pod de replicaset-elbarto y creación automática del reemplazo](../img/4.8.png)

### Escalado a 15 réplicas

Escalamos el ReplicaSet a 15 réplicas y observamos la creación de los nuevos Pods:

```bash
kubectl scale replicaset.apps/replicaset-elbarto --replicas=15
kubectl get all
```

![Escalado de replicaset-elbarto a 15 réplicas](../img/4.9.png)

### Eliminación del ReplicaSet

Por último, eliminamos el ReplicaSet completo y verificamos que todos sus Pods asociados desaparecen del clúster:

```bash
kubectl delete replicaset.apps/replicaset-elbarto
kubectl get all
```

![Eliminación de replicaset-elbarto y comprobación con kubectl get all](../img/4.10.png)

## Resumen de comandos

| Comando | Descripción |
| --- | --- |
| `kubectl apply -f <fichero.yaml>` | Crea o actualiza el ReplicaSet definido en el manifiesto. |
| `kubectl get all` | Lista Pods, Services y ReplicaSets activos en el namespace actual. |
| `kubectl describe replicasets.apps/<nombre>` | Muestra la configuración, estado y eventos del ReplicaSet. |
| `kubectl port-forward pods/<pod> 8002:80` | Redirige el puerto local `8002` al puerto `80` del Pod. |
| `kubectl delete pod/<pod>` | Elimina un Pod concreto (el ReplicaSet lo recreará automáticamente). |
| `kubectl scale replicaset.apps/<nombre> --replicas=<n>` | Escala el número de réplicas gestionadas por el ReplicaSet. |
| `kubectl delete replicaset.apps/<nombre>` | Elimina el ReplicaSet y todos los Pods que gestiona. |
