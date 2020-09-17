# Summary

First thing first, we need to [Enable Kubernetes](https://docs.docker.com/docker-for-windows/#kubernetes) in Docker Desktop for Windows. Once we do that we need to execute the commands:
```kubernetes
kubectl config get-contexts
kubectl config use-context docker-desktop
```
These commands will set our context to docker-desktop so we can use *kubectl* that is the Kubernetes CLI within the context environment.

## First commands
Once everything is up and running properly as mentioned in previous section, you should be able to use kubectl to interact with Kubernetes. Checkout your Kubernetes version using the command:
```kubernetes
kubectl version
```

## Create a namespace
You can find [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) in Kubernetes documentation, it will help us isolate our demo from other application running in the cluster, so lets execute the command to create a new namespace:
```kubernetes
kubectl create namespace demo
```

## Run my first POD
You can see the [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) definition in Kubernetes Documentation. Now we are going to open a text editor and create pod.yaml in the Demo directory that was created previously in this training.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-server
  namespace: demo
  labels:
    app: web-server
spec:
  containers:
    - name: web-server
      image: nginx:1.17.1-alpine
```
save the file as pod.yaml and execute the command within the demo directory to create the pod:
```kubernetes
kubectl create -f .\pod.yaml
```

## Get a list of resources
Kubernetes offers the *get* command to list resources, so to list the POD that was create we can use the command:
```kubernetes
kubectl get pods -n demo
```

You can use get with every resource we have in Kubernetes so you will obtain a list, if you want to list all resources regardless namespace you can use the --all-namespaces attribute like:
```kubernetes
kubectl get pods --all-namespaces
```

## Exposing PODs
So, if you have create a POD using a Deployment or a YAML file you can only access it after expose it. To do so Kubernetes has a Controller called [Service](https://kubernetes.io/docs/concepts/services-networking/service/). Now we are going to open a text editor and create Service.yaml in the Demo directory that was created previously in this training.
```yaml
apiVersion: v1
kind: Service
metadata:
    name: ws-service
    namespace: demo
spec:
    selector:
        app: web-server
    ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      name: http
      nodePort: 30888
    type: NodePort
```
save the file as service.yaml and execute the command within the demo directory to create the service:
```kubernetes
kubectl create -f .\service.yaml
```
**Notes**: 
- Kubernetes finds the pod using label selectors, when you have created the pod you have created a label *app: web-server*, this combined with the property *selector* within the service.yaml helps Kubernetes to track resources.
- Kubernetes works with a specific port range for type *nodePort* that is from 30000 to 32767 you can read more about (here)[https://kubernetes.io/docs/concepts/services-networking/service/#nodeport].
- we need to run to get the thernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address:
  ```
  ipconfig
  ```
  So we can access the web-server through the url http://[IP Address]:30888

## Describing resources
If you want to inspect a resource you can use the *describe* command in the desired resource like:
```kubernetes
kubectl describe pod web-server -n demo
```
or
```kubernetes
kubectl describe service ws-service -n demo
```

## Deleting resources
To delete a service you can execute the command:
```kubernetes
kubectl delete service ws-service -n demo
```
or
```kubernetes
kubectl delete -f .\service.yaml
```

And to delete a deployment you can use the command:
```kubernetes
kubectl delete deployment web-server -n demo
```
or
```kubernetes
kubectl delete -f .\pod.yaml
```