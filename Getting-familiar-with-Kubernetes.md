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
Namespaces works as Virtual Clusters, what means it help you to isolate applications one from another, so you can configure your application without care about make some other application within the cluster stop to work. You can learn more about [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) in Kubernetes documentation, lets create the namespace using the command:
```kubernetes
kubectl create namespace demo
```

## PODs
Pods are the smallest deployable units of computing that you can create and manage in Kubernetes.

A Pod (as in a pod of whales or pea pod) is a group of one or more containers, with shared storage/network resources, and a specification for how to run the containers. You can learn more about PODs in Kubernetes (documentation)[https://kubernetes.io/docs/concepts/workloads/pods/], this definition was taken from there.

#YAML
As we move forward you are going to see a different file extension called YAML that can be .yaml or .yml extension. This kind of files are commonly used for configuration files and it is the standard to write configurations files for Kubernetes, you can also use JSON but you will realize that for this kind of work YAML works very well.

#Kubernetes YAML Basics
You will see different kinds of YAML targeting Kubernetes and most of than will contain a structure similar to the above, so I will give a quick explanation about it:
```yaml
apiVersion: v1        # This is the API version that knows how to create your resource, it can and will change depending on what you want to create
kind: Pod             # This provides information about what kind of resource you want to create, if non provided the default is ClusterIP
metadata:             # From here until the end of this section are key pairs we are going to use to describe and filter pods, containers and so on, you can have this in many places
  name: web-server    # In this case is the name that will be attributed to the resource once it is created
  namespace: demo     # It is a manner of specify the namespace where you intend to create the resource
  labels:             # Labels are used in selectors, that is how you can create resources targeting other resources, it is a key pair and you can create the key and the pair you want
    app: web-server   # Here we are creating an app key and setting web-server as its value
```

## Run my first POD
Now we are going to open a text editor and create a pod.yaml file in the Demo directory that was created previously in this training.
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
then execute the command within the Demo directory to create the pod:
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