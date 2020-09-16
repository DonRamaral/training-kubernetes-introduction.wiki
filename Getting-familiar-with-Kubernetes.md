# Summary

First thing first, we need to (Enable Kubernetes)[https://docs.docker.com/docker-for-windows/#kubernetes] in Docker Desktop for Windows. Once we do that we need to execute the commands:
```kubernetes
kubectl config get-contexts
kubectl config use-context docker-desktop
```
This commands will set our context to docker-desktop so we can use *kubectl* that is the Kubernetes CLI within the context environment.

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
Now we are going to create POD first POD, you can find what are [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) in Kubernetes Documentation.
To do so, we can create a YAML file as you can see in the documentation or we can use the *create deployment* command that is going to create a pod for us. 

[Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) are Kubernetes Controllers that provides a declarative way to configure pods. So lets execute the command:
```kubernetes
kubectl create deployment --image=nginx:1.17.1-alpine -n demo web-server
```
Parameter list:
- **create**: Action we want to execute
- **deployment**: Kind of controller we are creating
- **--image=**: Specifies the image we are going to use in our POD
- **-n**: Specifies the namespace
- **web-server**: In this case is the name of our deployment and it also will be used as the POD name

Now we have create not one but two controllers one Deployment and one POD.

**Note**: Kubernetes wont let you access the pod unless you have configure a service, yet pods can communicate between each other with no service create.

## Get a list of resources
Kubernetes offers the *get* command to list resources, so we are going to list the deployment we have just create using the command:
```kubernetes
kubectl get deployments -n demo
```

To get the POD that was create we can use the command:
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
- Kubernetes works with a specific port range for type *nodePort* that is from 30000 to 32767 you can read more about (here)[https://kubernetes.io/docs/concepts/services-networking/service/#nodeport].
- we need to run to get the thernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address:
  ```
  ipconfig
  ```
  So we can access the web-server through the url http://[IP Address]:30888

## Removing resources
To remove a service you can execute the command:
```kubernetes
kubectl delete service ws-service -n demo
```

And to remove a deployment you can use the command:
```kubernetes
kubectl delete deployment web-server -n demo
```