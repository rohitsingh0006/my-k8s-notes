
# Day 5 : Workload Management

Kubernetes provides several built-in APIs for declarative management of your workloads and the components of those workloads.
🚀The built-in APIs for managing workloads are:
- ✔️Replication conlroller (Legacy)
- ✔️Replica Set
- ✔️Deployment
- ✔️Daemonset
- ✔️statefulset

## 🚀Replication Controller

✔️Typically we want to replicate our containers i.e. our application, for several reasons which include reliability, load balancing, and scaling. By having multiple versions of the application we prevent problems of one or more pods fail.

✔️The Replication Controller is the original form of Replication in Kubernetes. It is been replaced by Replica sets. But, as the Replication Controller is widely used it is worth understanding what is it and how it works.

✔️Replication Controller enables us to easily create multiple pods. If we make sure that a number of pods always exists. If a pod crashes, the Replication Controller replaces it with a new pod. The Replication Controller also provides other benefits such as the ability to scale the number of pods and to update or delete multiple pods with a single command.

✔️The Replication Controller can have an optional selector and spec, where we can provide the labels used in the pods which is used to label query over the pods that should match with the replica count. When the selector is not provided it will assume that the provided template labels will be used as the selector.

Here is an example:

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: rc-test
  namespace: test-rc
  labels:
    type: replica-set
    env: demo
spec:
  template:
    metadata:
      labels:
        type: replica-set
        env: demo
    spec:
      containers:
      - name: nginx-container
        image: nginx
        ports:
        - containerPort: 80
  replicas: 3
```

Now let's run it:

```bash
kubectl apply -f test-rc.yaml
```
To check:
```bash
kubectl get pods -o wide
```

## 🚀Replica-set
✔️Replica Sets are declared in the same way as Replication Controller **except that they have more options for the selectors**. The Selector is mandatory for Replica sets as match labels you can provide the pod labels to query the pods to match with the replica count.
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: rc-test
  namespace: test-rs
  labels:
    type: replica-set
    env: demo
spec:
  template:
    metadata:
      labels:
        type: replica-set
        env: demo
    spec:
      containers:
      - name: nginx-container
        image: nginx
        ports:
        - containerPort: 80
  replicas: 3
  selector:
    matchLabels:
      env: demo
```

☑️Now let's run it:
```bash
kubectl apply -f test-rs.yaml
```

To check:
```bash
kubectl get replicaset
```
\- OR -
```bash
kubectl get rs
```
```bash
kubectl get po
```
✔️another example of replicaset with match-expression
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchExpressions:
    - key: app
      operator: In
      values:
      - nginx
    - key: env
      operator: NotIn
      values:
      - prod
  template:
    metadata:
      labels:
        app: nginx
        env: dev
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
```
☑️Now let's run it:
```bash
kubectl apply -f test-rs.yml
```
Check it:
```bash
kubectl get rs
```
```bash
kubectl get po
```

## 🚀Deployment
✔️A Deployment manages a set of Pods to run an application workload, usually one that doesn't maintain state. You describe a desired state in a Deployment, and the Deployment Controller changes the actual state to the desired state at a controlled rate.

Create:

deployment.yaml
```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
  namespace: devops
  labels:
    env: demo
spec:
  template:
    metadata:
      name: nginx
      namespace: devops
      labels:
        env: demo
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
  replicas: 3
  selector:
    matchLabels:
      env: demo
```
☑️Now let's run it:
```bash
kubectl apply -f deploy.yml
```
Check it:
```bash
kubectl get deploy
```
```bash
kubectl get po
```

## 🚀 Daemonset
A DaemonSet ensures that one Pod runs on every eligible node in a Kubernetes cluster. Common use cases:

Log collection (Fluentd, Filebeat)
Node monitoring
Networking agents

Example:

Suppose your Kubernetes cluster has 3 worker nodes. A DaemonSet will automatically create one Pod on each eligible node.

If a fourth eligible node joins, Kubernetes automatically creates another Pod on that node.

Create:

daemonset.yaml
```bash
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
spec:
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
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply and verify:
```bash
kubectl apply -f daemonset.yaml

kubectl get daemonset

kubectl get pods -o wide
```
Note: 
* No replicas field is required.
* Pod count depends on the number of eligible nodes.
* Useful for node-level services.

## 🚀 Statefulset

A StatefulSet runs a group of Pods, and maintains a sticky identity for each of those Pods. This is useful for managing applications that need persistent storage or a stable, unique network identity. Manages the deployment and scaling of a set of Pods, and provides guarantees about the ordering and uniqueness of these Pods.

Common use cases:
* Databases like MySQL, PostgreSQL, etc.
* Persistent storage
* Other stateful applications

Unlike Deployments, StatefulSets maintain stable Pod identities even when Pods are recreated.

Create:

statefulset.yaml
```bash
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app: headless
  name: headless
spec:
  serviceName: headless-service
  replicas: 3
  selector:
    matchLabels:
      app: headless
  template:
    metadata:
      labels:
        app: headless
    spec:
      containers:
      - image: nginx
        name: nginx
```

myheadless-svc.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: headless-service
spec:
  clusterIP: None
  selector:
    app: headless
  ports:
  - name: http
    port: 80
    targetPort: 80
```

Apply and verify:

```bash
kubectl apply -f statefulset.yaml,myheadless-svc.yaml
kubectl get sts,svc
kubectl get pods -o wide
kubectl exec -it pod-id-0 -- /bin/bash
# cd /usr/share/nginx/html
# echo "my sts-0" > index.html
kubectl apply -f https://k8s.io/examples/admin/dns/dnsutils.yaml
kubectl exec -it dnsutils -- /bin/sh
# nslookup headless-service
# nslookup headless-0.headless-service.default.svc.cluster.local
# curl headless-0.headless-service.default.svc.cluster.local
```




## Documentation

[Documentation for Overview](https://kubernetes.io/docs/concepts/overview/)

[Documentation for Components](https://kubernetes.io/docs/concepts/overview/components/)
