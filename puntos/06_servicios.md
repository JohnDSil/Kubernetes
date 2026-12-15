## Introduccion

Un **Service** (servicio) en Kubernetes es una abstracción de red que proporciona una **IP fija y un nombre DNS estable** para acceder a un conjunto de Pods seleccionados mediante etiquetas (*labels*). Como los Pods son efímeros y su IP cambia al reiniciarse o escalarse, el Service cumple tres funciones principales:

1. **Hacer de intermediario entre los distintos Deployments**, permitiendo que los servicios internos se comuniquen entre sí de forma estable.
2. **Permitir acceder desde el exterior a un Deployment** (por ejemplo, mediante `NodePort` o `LoadBalancer`).
3. **Balancear la carga automáticamente entre los distintos Pods** disponibles detrás del servicio.

### `ClusterIP` vs `NodePort`

- **`ClusterIP` (por defecto):** expone el servicio mediante una IP virtual **accesible únicamente desde dentro del clúster**. Se usa para la comunicación interna entre componentes (por ejemplo, del *frontend* a una base de datos como Redis).
- **`NodePort`:** además de crear un `ClusterIP` interno, abre un puerto estático (rango `30000–32767`) en todos los nodos del clúster para permitir el **acceso desde el exterior** mediante `<IP-del-nodo>:<NodePort>`.

**Diferencia principal:** `ClusterIP` limita el tráfico al interior del clúster (comunicación privada entre servicios), mientras que `NodePort` expone el servicio hacia fuera a través de un puerto en la IP de los nodos.

## 6.1 Servicio `ClusterIP` para MariaDB

Primero desplegamos el Deployment de MariaDB ([mariadb-deployment.yaml](../ficheros/mariadb-deployment.yaml)):

```bash
kubectl apply -f mariadb-deployment.yaml
kubectl get all
```

![Despliegue del Deployment de MariaDB](../img/6.1.png)

A continuación definimos su Service de tipo `ClusterIP` en `mariadb-srv (1).yaml`:

![Definición del Service ClusterIP de MariaDB con targetPort](../img/6.2.png)

### Conceptos clave de la captura: `selector` y `targetPort`

- **`selector` (`app: mariadb`):** indica **a qué Pods debe enviar el tráfico el Service**. Busca todos los Pods del clúster cuyas etiquetas (*labels*) coincidan con las especificadas en `selector` (en este caso, los Pods creados por [mariadb-deployment.yaml](../ficheros/mariadb-deployment.yaml), que tienen `labels: app: mariadb` dentro de `spec.template.metadata.labels`). Si los Pods se recrean o escalan, el Service detecta automáticamente las nuevas instancias gracias a esa etiqueta.
- **`targetPort` (`db-port`):** indica **en qué puerto del contenedor dentro del Pod** debe entregarse el tráfico que recibe el Service por su puerto `port: 3306`. En la captura, en lugar de usar directamente el número de puerto, hace referencia al **nombre del puerto (`db-port`)** definido en [mariadb-deployment.yaml](../ficheros/mariadb-deployment.yaml) (`spec.template.spec.containers[].ports`):

```yaml
ports:
  - name: db-port
    containerPort: 3306
```

De este modo, `selector` decide **qué Pods** reciben el tráfico (`app: mariadb`) y `targetPort` decide **a qué puerto de esos Pods** se reenvía (`db-port` → `3306`).

### Creación y comprobación del Service `mariadb`

Aplicamos el manifiesto del servicio y comprobamos con `kubectl get all` que se ha creado `service/mariadb` de tipo `ClusterIP` con su IP interna (`10.110.210.23`) exponiendo el puerto `3306/TCP`:

```bash
kubectl apply -f "mariadb-srv (1).yaml"
kubectl get all
```

![Creación y comprobación del Service ClusterIP de MariaDB](../img/6.3.png)
