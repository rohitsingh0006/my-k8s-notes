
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

Here is an example, create file 01-my-rc.yaml (see manifests folder)

Now let's run and verify it:
```yaml
kubectl apply -f 01-my-rc.yaml
kubectl get replicationcontroller
kubectl get rc
kubectl get po
kubectl get rc,po
```

-OR-
```bash
kubectl get pods -o wide
```

## 🚀Replica-set
✔️Replica Sets are declared in the same way as Replication Controller **except that they have more options for the selectors**. The Selector is mandatory for Replica sets as match labels you can provide the pod labels to query the pods to match with the replica count.

Here is an example, create file 02-my-rs-01.yaml (see manifests folder)

☑️Now let's run and verify it:
```yaml
kubectl apply -f 02-my-rs-01.yaml
kubectl get replicaset
```

-OR-
```bash
kubectl get rs,po
```

✔️another example of replicaset with match-expression, create file 02-my-rs-02.yaml (see manifests folder)

☑️Now let's run and verify it:
```yaml
kubectl apply -f 02-my-rs-02.yaml
kubectl get replicaset
```

-OR-
```bash
kubectl get rs,po
```

## 🚀Deployment
✔️A Deployment manages a set of Pods to run an application workload, usually one that doesn't maintain state. You describe a desired state in a Deployment, and the Deployment Controller changes the actual state to the desired state at a controlled rate.

Here is an example, create file 03-my-deploy.yaml (see manifests folder)

☑️Now let's run and verify it:
```bash
kubectl apply -f 03-my-deploy.yaml
kubectl get deploy,po
kubectl get po
```

☑️Now let's see how to scale in deployment:
```bash
kubectl set image deploy/mydeploy mynginx=nginx:1.29.0
```
To check if image has now changed run:
```bash
kubectl describe deploy/mydeploy
```

To check history:
```bash
kubectl rollout history deploy/mydeploy
```

To rollback and check history:
```bash
kubectl rollout undo deploy/mydeploy
kubectl rollout history deploy/mydeploy
```


## 🚀 Daemonset
A DaemonSet defines Pods that provide node-local facilities. These might be fundamental to the operation of your cluster, such as a networking helper tool, or be part of an add-on.
A DaemonSet ensures that all (or some) Nodes run a copy of a Pod. As nodes are added to the cluster, Pods are added to them. As nodes are removed from the cluster, those Pods are garbage collected. Deleting a DaemonSet will clean up the Pods it created.

Some typical uses of a DaemonSet are:

* running a cluster storage daemon on every node
* running a logs collection daemon on every node
* running a node monitoring daemon on every node

In a simple case, one DaemonSet, covering all nodes, would be used for each type of daemon. A more complex setup might use multiple DaemonSets for a single type of daemon, but with different flags and/or different memory and cpu requests for different hardware types.

some exapmles of ds-workloads are monitoring-agent, logging-agent, kube-proxy, weave-net, flannel, calico

Here is an example, create file 04-my-ds.yaml (see manifests folder)

☑️Now let's run and verify it:
```bash
kubectl apply -f 04-my-ds.yaml
kubectl get daemonset
kubectl get ds,po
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

Here is an example, create files 05-my-sts-01.yaml 05-my-sts-headless-service-02.yaml (see manifests folder)

☑️Now let's run and verify it:
```bash
kubectl apply -f 05-my-sts-01.yaml,05-my-sts-headless-service-02.yaml
kubectl get statefulset
kubectl get sts,po,svc
kubectl apply -f https://k8s.io/examples/admin/dns/dnsutils.yaml
kubectl get po -o wide
kubectl exec -it po/dnsutils -- /bin/sh
/ # nslookup headless-service
/ # nslookup headless-0.headless-service.default.svc.cluster.local
/ # nslookup headless-1.headless-service.default.svc.cluster.local
/ # nslookup headless-2.headless-service.default.svc.cluster.local
/ # curl headless-2.headless-service.default.svc.cluster.local
```
✔️another example of replicaset with persistent volume and dynamic persistent volume claim
create files 06-my-sts-pv-01.yaml,06-my-sts-02.yaml and 06-my-sts-externalname-svc-03.yaml (see manifests folder)

☑️Apply and verify:
```bash
kubectl apply -f 06-my-sts-pv-01.yaml,06-my-sts-02.yaml,06-my-sts-externalname-svc-03.yaml
kubectl get pv,pvc
kubectl get svc
kubectl apply -f https://k8s.io/examples/admin/dns/dnsutils.yaml
kubectl exec -it pod/dnsutils -- /bin/sh
/ # nslookup nginx-static-headless
/ # nslookup my-static-statefulset-0.nginx-static-headless.default.svc.cluster.local
/ # nslookup mydatabase
```

Here if you delete any of the statefulset-pod it will be recreated with the same pvc having the same pv.



## Documentation

[Documentation for Overview](https://kubernetes.io/docs/concepts/overview/)

[Documentation for Components](https://kubernetes.io/docs/concepts/overview/components/)
