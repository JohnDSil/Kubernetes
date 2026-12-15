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

### ¿Dónde está y a qué apunta `targetPort` en la captura?

- En la captura, el campo `targetPort: db-port` se encuentra dentro de `spec.ports` (justo debajo de `port: 3306`).
- En lugar de indicar directamente el número de puerto del contenedor, utiliza el **nombre del puerto (`db-port`)**, que apunta a la definición de puertos del contenedor en [mariadb-deployment.yaml](../ficheros/mariadb-deployment.yaml) (`spec.template.spec.containers[].ports`):

```yaml
ports:
  - name: db-port
    containerPort: 3306
```

De este modo, todo el tráfico que llega al puerto `3306` del Service `mariadb` se redirige al puerto nombrado `db-port` (`containerPort: 3306`) de los Pods seleccionados por `selector.app: mariadb`.
