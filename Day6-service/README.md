# Day 6 : Services in Kubernetes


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

Suppose you have a Kubernetes cluster with three worker nodes.
|Pod          |IP address  |
| :---        | :---:      |
|worker-1  |192.168.1.101 |
|worker-2  |192.168.1.102 |
|worker-3  |192.168.1.103 |

You deploy Nginx with three replicas and expose it through NodePort 30001.

Normally, you can access the application using:

```bash
http://192.168.1.101:30001

http://192.168.1.102:30001

http://192.168.1.103:30001
```

This assumes that node networking, firewall rules, and applicable Service traffic policies allow the connections. Even if a particular node doesn't run an Nginx Pod, its NodePort can forward traffic to an eligible Pod on another node.
Create file:

Create:

nodeport-service.yaml
```bash
apiVersion: v1
kind: Service

metadata:
  name: nginx-nodeport

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30001
```

how to deploy:
```bash
kubectl apply -f nodeport-service.yaml
```

check the service:
```bash
kubectl get svc nginx-nodeport
```

for example:
```bash
NAME             TYPE       CLUSTER-IP     PORT(S)
nginx-nodeport   NodePort   10.96.20.60    80:30001/TCP
```

check node IP address:
```bash
kubectl get nodes -o wide
```

### When should you use NodePort?

✔️Kubernetes learning environments

✔️Homelab clusters

✔️Testing applications externally

✔️Applications behind an existing external load balancer

## LoadBalancer Service
A LoadBalancer Service exposes an application through an external load-balancing system.

It is commonly used in managed Kubernetes environments such as:

Azure Kubernetes Service (AKS)
Amazon EKS
Google Kubernetes Engine (GKE)

For example, when you create a supported LoadBalancer Service in AKS, the Azure cloud integration can configure an Azure Load Balancer.

Kubernetes documentation explains that a LoadBalancer Service relies on an implementation provided by the cloud provider or another compatible load-balancer controller.

Real-world example

Imagine you have deployed an e-commerce application.

Customers need to access it through the internet.

Your Kubernetes Pods are running on private cluster networking.

You create a LoadBalancer Service.

Example traffic flow:

```bah
Customer Browser
       |
       v
Public IP: 20.50.60.70
       |
       v
Cloud Load Balancer
       |
       v
Kubernetes Service
       |
       v
Nginx Pods
```

Create:

loadbalancer-service.yaml

```bash
apiVersion: v1
kind: Service

metadata:
  name: nginx-loadbalancer

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

how to deploy:
```bash
kubectl apply -f loadbalancer-service.yaml
```

how to check
```bash
kubectl get svc nginx-loadbalancer
```

sample output:
```bash
NAME                 TYPE           CLUSTER-IP     EXTERNAL-IP
nginx-loadbalancer   LoadBalancer   10.96.20.70    20.50.60.70
```

how to access:
```bash
http://20.50.60.70
```

### What happens on a local Kubernetes cluster?
If you're using a local cluster on VMware, bare-metal Kubernetes, or a similar environment, simply creating a LoadBalancer Service may not allocate an external IP address.

You might see:
```bash
EXTERNAL-IP
<pending>
```

### When should you use LoadBalancer?
✔️Public-facing websites

✔️External application APIs

✔️Applications requiring access through a cloud load balancer


Note: Public LoadBalancer Services can expose applications to external clients. Apply appropriate network and application security controls.

## ExternalName Service

ExternalName is different from the Services we discussed earlier. It doesn't route traffic directly to a group of Pods. Instead, it provides a Kubernetes Service DNS name that maps to another DNS name. This mapping uses a DNS CNAME record.

for example:
Suppose your application connects to an external database.

Its hostname is:
```bash
database.example.com
```

Rather than configuring that hostname throughout your application, you want to refer to it using:
```bash
external-database
```

You can achieve this using ExternalName.

For example:

```bash
Application
     |
     v
external-database
     |
     v
DNS CNAME
     |
     v
database.example.com
```
Here, database.example.com is an example hostname, not an actual database provided for this exercise.

Create:

postgres.yaml
```bash
apiVersion: apps/v1
kind: Deployment

metadata:
  name: postgres

spec:
  replicas: 1

  selector:
    matchLabels:
      app: postgres

  template:
    metadata:
      labels:
        app: postgres

    spec:
      containers:
        - name: postgres
          image: postgres:16

          env:
            - name: POSTGRES_DB
              value: myappdb

            - name: POSTGRES_USER
              value: appuser

            - name: POSTGRES_PASSWORD
              value: labpassword123

          ports:
            - containerPort: 5432

---
apiVersion: v1
kind: Service

metadata:
  name: postgres-db

spec:
  type: ClusterIP

  selector:
    app: postgres

  ports:
    - port: 5432
      targetPort: 5432
```

externalname.yaml
```bash
apiVersion: v1
kind: Service

metadata:
  name: mydatabase

spec:
  type: ExternalName

  externalName: postgres-db.default.svc.cluster.local
```

How to deploy:
```bash
kubectl apply -f postgres.yaml,externalname.yaml
```

how to check:
```bash
kubectl get svc,deploy
```

sample output:
```bash
NAME                     TYPE           CLUSTER-IP     EXTERNAL-IP                             PORT(S)    AGE
service/mydatabase       ExternalName   <none>         postgres-db.default.svc.cluster.local   <none>     23h
service/postgres-db      ClusterIP      10.98.239.88   <none>                                  5432/TCP   23h

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/postgres           1/1     1            1           23h
```

How to test DNS resolution
```bash
kubectl run dns-test --image=busybox:1.36 --restart=Never --rm -it -- nslookup mydatabase
```

Run this in the namespace containing the Service.

The DNS response should identify the configured external hostname.

Important: ExternalName itself does not establish a database connection or provide credentials. The destination must exist, be reachable, and support the connection.

For HTTP and HTTPS traffic, be careful: the URL hostname, HTTP Host header, and TLS certificate name may need to match the external destination.

### When should you use ExternalName?
✔️Providing DNS aliases for external databases

✔️Referring to externally hosted applications

✔️Abstracting backend DNS hostnames from application configuration

## Headless Service

A Headless Service is a Kubernetes Service that doesn't receive a ClusterIP.
It is created using:
```bash
clusterIP: None
```

Important distinction: Headless isn't a separate value for spec.type.

Instead, it is typically a ClusterIP Service configured without a virtual Service IP.

For a Headless Service with a Pod selector, Kubernetes DNS can return the IP addresses of the eligible backend Pods rather than a single virtual Service IP.

### Why do we need it?

Let's understand through an example.

Suppose you have a MongoDB replica set running on three Pods:

|Pod          |IP address  |
| :---        | :---:      |
|mongodb-0  |10.244.1.10 |
|mongodb-1  |10.244.1.11 |
|mongodb-2  |10.244.1.12 |

An application or database component may need to discover the individual MongoDB instances.

Regular ClusterIP Services provide a shared virtual endpoint.

But sometimes, a distributed application needs information about individual Pods.

This is where Headless Services are useful.

### How it works

When a client queries the DNS name of a selector-based Headless Service, it can receive multiple Pod IP addresses.

For example:
```bash
mongodb-headless.default.svc.cluster.local
```

An illustrative DNS response might contain:
```bash
10.244.1.10
10.244.1.11
10.244.1.12
```

This allows clients to discover backend instances directly.

Unlike a normal ClusterIP Service, Headless Services don't provide the same virtual-IP load-balancing mechanism.

Create:

headless-service.yaml
```bash
apiVersion: v1
kind: Service

metadata:
  name: nginx-headless

spec:
  clusterIP: None

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

How to deploy:
```bash
kubectl apply -f headless-service.yaml
```

how to check:

```bash
kubectl get svc nginx-headless
```

sample output:
```bash
NAME             TYPE        CLUSTER-IP   PORT(S)
nginx-headless   ClusterIP   None         80/TCP
```

### How to test DNS

run
```bash
kubectl run dns-test --image=busybox:1.36 --restart=Never --rm -it -- nslookup nginx-headless
```

### When should you use Headless Services?

✔️StatefulSets

✔️Distributed databases

✔️Applications needing Pod-level discovery

✔️Systems where clients manage their own connections to individual backends

## Comparison of All Five Services

|Service          |Primary purpose  | ClusterIP  |External access  |
| :---        | :---:      |  :---:     |  :---:     |
|ClusterIP  |Internal application communication | Yes | Not directly |
|NodePort  |Expose via node IP and port | Yes | Via reachable node IP |
|LoadBalancer  |Expose using external load balancing | Usually yes | Yes, depending on configuration |
|ExternalName  |Provide DNS alias | No | Not an exposure mechanism |
|Headless  |Discover individual backends | No | Not directly provided |

### Important Kubernetes Service Commands

```bash
kubectl get svc
kubectl get svc -A
kubectl describe svc nginx-clusterip
kubectl get svc nginx-clusterip -o yaml
kubectl get pods -l app=nginx -o wide
kubectl get endpointslices -l kubernetes.io/service-name=nginx-clusterip
kubectl delete svc nginx-clusterip
```
