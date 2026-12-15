# 5. Deployments

Un **Deployment** gestiona de forma declarativa los **ReplicaSets** y los **Pods**, permitiendo realizar despliegues controlados, actualizaciones progresivas (*rolling updates*), seguimiento del historial de cambios y reversiones (*rollbacks*) sin interrumpir el servicio.

## 5.1 Despliegue y gestión de un Deployment (`deployment-nginx`)

### Creación y comprobación de recursos

Aplicamos el manifiesto `nginx-deployment.yaml` y verificamos con `kubectl get all` que el Deployment ha creado automáticamente su ReplicaSet y las 2 réplicas de Pods en estado `Running`:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get all
```

![Creación de deployment-nginx y listado de recursos con kubectl get all](../img/5.1.png)

### Redirección de puertos hacia el Deployment

Podemos redirigir un puerto local directamente al Deployment para acceder a la aplicación:

```bash
kubectl port-forward deployment.apps/deployment-nginx 8002:80
```

![Redirección de puertos del Deployment deployment-nginx](../img/5.2.png)

### Inspección y logs del Deployment

Consultamos los detalles completos del Deployment (estrategia `RollingUpdate`, plantilla del Pod, condiciones y eventos de escalado) con `kubectl describe`:

```bash
kubectl describe deployments.apps/deployment-nginx
```

![Detalles de deployment-nginx con kubectl describe](../img/5.3.png)

También podemos consultar los registros de salida de los contenedores gestionados por el Deployment con `kubectl logs`:

```bash
kubectl logs deployment.apps/deployment-nginx
```

![Consulta de logs de deployment-nginx](../img/5.4.png)

## 5.2 Despliegue, actualizaciones y rollback de MediaWiki

En esta práctica trabajamos con el manifiesto [mediawiki-deployment.yaml](../ficheros/mediawiki-deployment.yaml) para desplegar **MediaWiki**, registrar el historial de revisiones, actualizar versiones y comprobar la recuperación ante una actualización fallida mediante *rollback*.

Ejemplo del manifiesto ([mediawiki-deployment.yaml](../ficheros/mediawiki-deployment.yaml)):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mediawiki
  labels:
    app: mediawiki
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mediawiki
  template:
    metadata:
      labels:
        app: mediawiki
    spec:
      containers:
      - name: contenedor-mediawiki
        image: mediawiki:1.38.5
        ports:
        - containerPort: 80
```

### Primer despliegue (`MediaWiki 1.38.5`)

Eliminamos el Deployment anterior de Nginx, aplicamos el manifiesto de MediaWiki y comprobamos los recursos creados:

```bash
kubectl delete deployments.apps/deployment-nginx
kubectl apply -f mediawiki-deployment.yaml
kubectl get all
```

![Eliminación de deployment-nginx y primer despliegue de MediaWiki](../img/5.5.png)

Redirigimos el puerto local `8002` al puerto `80` del Deployment `mediawiki`:

```bash
kubectl port-forward deployment.apps/mediawiki 8002:80
```

![Port-forward de MediaWiki en el puerto 8002](../img/5.6.1.png)

Al abrir `http://localhost:8002` en el navegador comprobamos que se sirve **MediaWiki 1.38.5**:

![Verificación en navegador de MediaWiki 1.38.5](../img/5.6.png)

### Anotación de revisiones e historial (`rollout history`)

Para registrar el motivo de cada despliegue en el historial de revisiones se utiliza la anotación `kubernetes.io/change-cause`. En una primera prueba con una errata en el nombre de la anotación (`chage-cause`), el campo `CHANGE-CAUSE` aparece como `<none>`:

```bash
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="primer despliegue. Desplegamos la version 1.38.5"
kubectl rollout history deployment.apps/mediawiki
```

![Prueba de anotación e historial de revisiones en deployment-mediawiki](../img/5.7.png)

Limpiamos los recursos del clúster para repetir el despliegue de forma limpia y comprobamos con `kubectl get all`:

```bash
kubectl delete --all all
kubectl get all
```

![Limpieza de todos los recursos del namespace default](../img/5.8.png)

Volvemos a desplegar `mediawiki-deployment.yaml` desde el directorio `ficheros/` y verificamos que el Pod está `Running`:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl get all
```

![Nuevo despliegue limpio de MediaWiki](../img/5.9.png)

Redirigimos el puerto local `8090` al puerto `80` del Deployment para comprobar el acceso:

```bash
kubectl port-forward deployment.apps/mediawiki 8090:80
```

![Port-forward de MediaWiki en el puerto 8090](../img/5.10.png)

### Actualización a `MediaWiki 1.39.1` (Revisión 2)

Modificamos la imagen en `mediawiki-deployment.yaml` a la versión `1.39.1`, aplicamos el cambio, añadimos la anotación `kubernetes.io/change-cause` y revisamos el historial de revisiones:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="primer despliegue. Desplegamos la version 1.39.1"
kubectl rollout history deployment.apps/mediawiki
```

![Actualización a MediaWiki 1.39.1 e historial de revisiones](../img/5.11.png)

Volvemos a abrir el `port-forward` en el puerto `8090` y verificamos en `http://localhost:8090` que ahora se está ejecutando **MediaWiki 1.39.1**:

![Comprobación en navegador de MediaWiki 1.39.1](../img/5.12.png)

### Actualización fallida con imagen inexistente (`mediawiki:2`, Revisión 3)

Cambiamos la imagen en [mediawiki-deployment.yaml](../ficheros/mediawiki-deployment.yaml) a `mediawiki:2` (una etiqueta que no existe), aplicamos la configuración y anotamos la revisión 3:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="tercer despliegue. Desplegamos la version 2"
kubectl rollout history deployment.apps/mediawiki
```

![Despliegue de la revisión 3 con versión 2 e historial](../img/5.13.png)

Al inspeccionar el estado con `kubectl get all`, observamos que el nuevo Pod entra en estado `ImagePullBackOff`, pero Kubernetes mantiene activo y en estado `Running` el Pod de la revisión anterior (`mediawiki-67fb5fddb7-6k6qw`) para no interrumpir el servicio:

```bash
kubectl port-forward deployment.apps/mediawiki 8090:80
kubectl get all
```

![Error ImagePullBackOff en la revisión 3 manteniendo activo el Pod anterior](../img/5.14.png)

### Reversión (*Rollback*) a la revisión 1

Para revertir el despliegue fallido y volver a la revisión 1 (`MediaWiki 1.38.5`), ejecutamos `kubectl rollout undo --to-revision=1` y comprobamos de nuevo el acceso mediante `port-forward`:

```bash
kubectl rollout undo deployment.apps/mediawiki --to-revision=1
kubectl port-forward deployment.apps/mediawiki 8090:80
```

![Rollback a la revisión 1 y comprobación con port-forward](../img/5.15.png)

## 5.3 Despliegue multicapa: Guestbook y Redis

En este ejercicio desplegamos una aplicación compuesta por dos capas mediante dos Deployments independientes: un *frontend* web (**Guestbook**) con 3 réplicas y un *backend* de almacenamiento en memoria (**Redis**) con 1 réplica.

### Despliegue del frontend (`guestbook-deployment.yaml`)

Manifiesto [guestbook-deployment.yaml](../ficheros/guestbook-deployment.yaml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook
  labels:
    app: guestbook
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
      - name: contenedor-guestbook
        image: iesgn/guestbook
        ports:
          - name: http-server
            containerPort: 5000
```

Aplicamos el manifiesto y comprobamos la creación del Deployment, su ReplicaSet y los 3 Pods:

```bash
kubectl apply -f guestbook-deployment.yaml
kubectl get all
```

![Despliegue del Deployment guestbook y creación de las 3 réplicas](../img/5.16.png)

### Despliegue del backend (`redis-deployment.yaml`)

Manifiesto [redis-deployment.yaml](../ficheros/redis-deployment.yaml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
      tier: backend
  template:
    metadata:
      labels:
        app: redis
        tier: backend
    spec:
      containers:
        - name: contenedor-redis
          image: redis
          ports:
            - name: redis-server
              containerPort: 6379
```

Desplegamos Redis y verificamos con `kubectl get all` que tanto las 3 réplicas de `guestbook` como la réplica de `redis` se encuentran en estado `Running`:

```bash
kubectl apply -f redis-deployment.yaml
kubectl get all
```

![Despliegue de redis y comprobación de guestbook y redis en estado Running](../img/5.17.png)

### Acceso a Guestbook mediante `port-forward`

Redirigimos el puerto local `8090` al puerto `5000` del Deployment `guestbook` para acceder a la aplicación:

```bash
kubectl port-forward deployment.apps/guestbook 8090:5000
```

![Redirección de puertos del Deployment guestbook en el puerto 8090](../img/5.18.png)

## Resumen de comandos

| Comando | Descripción |
| --- | --- |
| `kubectl apply -f <fichero.yaml>` | Crea o actualiza un Deployment a partir de un manifiesto YAML. |
| `kubectl get all` | Muestra Pods, Services, Deployments y ReplicaSets activos. |
| `kubectl describe deployments.apps/<nombre>` | Muestra la configuración, estrategia de actualización y eventos del Deployment. |
| `kubectl logs deployment.apps/<nombre>` | Muestra los logs de un Pod del Deployment. |
| `kubectl port-forward deployment.apps/<nombre> <puerto_local>:80` | Redirige un puerto local hacia el puerto del Deployment. |
| `kubectl annotate deployment.apps/<nombre> kubernetes.io/change-cause="<motivo>"` | Registra la causa del cambio en el historial de revisiones. |
| `kubectl rollout history deployment.apps/<nombre>` | Consulta el historial de revisiones del Deployment. |
| `kubectl rollout undo deployment.apps/<nombre> --to-revision=<n>` | Revierte el Deployment a una revisión concreta. |
| `kubectl delete deployments.apps/<nombre>` | Elimina el Deployment y sus ReplicaSets/Pods asociados. |
