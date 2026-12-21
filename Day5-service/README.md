# Day 5 : Services in Kubernetes


🚀Suppose you have a Deployment running three Nginx Pods. Each Pod has its own IP address:

|Pod          |IP address  |Application port|
| :---        | :---:      | ---:           |
|nginx-pod-1  |10.244.1.10 |80              |
|nginx-pod-2  |10.244.1.11 |80              |
|nginx-pod-3  |10.244.1.12 |80              |

Now imagine:

Your application needs to communicate with these Pods.
One Pod crashes.
Kubernetes creates a replacement Pod.
The replacement may receive a different IP address.

Problem: How will your application know the new Pod's IP address?

Solution: Kubernetes Service. Instead of connecting directly to individual Pod IPs, an application connects to the Service.

A Kubernetes Service is a networking object that provides a stable way to access an application running inside one or more Pods. The Service provides a stable endpoint and directs traffic to the appropriate backend Pods. Kubernetes uses labels, selectors, and endpoint information to associate Services with their backends.

🚀The services we have in k8s:
- ✔️ClusterIP
- ✔️NodePort
- ✔️LoadBalancer
- ✔️ExternalName
- ✔️Headless Service

## ClusterIP Service
ClusterIP is the default Kubernetes Service type. It exposes an application using an internal cluster IP address. This Service is designed for communication inside the Kubernetes cluster.
Create the following files:

nginx-deployment.yaml
```bash
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```
clusterip-service.yaml
```bash
apiVersion: v1
kind: Service

metadata:
  name: nginx-clusterip

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```
```bash
kubectl apply -f nginx-deployment.yaml

kubectl apply -f clusterip-service.yaml
```

Verify:
```bash
kubectl get pods

kubectl get svc
```

sample output:
```bash
NAME              TYPE        CLUSTER-IP     PORT(S)
nginx-clusterip   ClusterIP   10.96.20.50    80/TCP
```

Also, verify with this:
```bash
kubectl run curl-test --image=curlimages/curl --restart=Never --rm -it -- curl http://nginx-clusterip:80
```

### Key points
✔️Used for internal communication.

✔️Doesn't directly expose the application to the internet.

✔️Provides a stable Service IP and DNS name.

✔️Can distribute traffic across multiple eligible backend Pods.


## NodePort Service
NodePort exposes an application on a port of the Kubernetes nodes. By default, Kubernetes allocates NodePorts from the range 30000–32767, unless the cluster has been configured differently. NodePort builds on ClusterIP functionality and exposes the Service through a node port. It allows clients to access an application using:

```bash
<Node-IP>:<NodePort>
```

for example:
```bash
http://192.168.1.100:30001
```
Here:

192.168.1.100 is the node IP.

30001 is the NodePort.


```bash
```
```bash
```
```bash
```







