# Summary

First things first, we need to [Enable Kubernetes](https://docs.docker.com/docker-for-windows/#kubernetes) in Docker Desktop for Windows. Once we do that we need to execute the commands:
```kubernetes
kubectl config get-contexts
kubectl config use-context docker-desktop
```
These commands will set our context to docker-desktop so we can use *kubectl* that is the Kubernetes CLI within the context environment.

## First commands
Once everything is up and running properly as mentioned in the previous section, you should be able to use kubectl to interact with Kubernetes. Checkout your Kubernetes version using the command:
```kubernetes
kubectl version
```

## Create a namespace
Namespaces work as Virtual Clusters. What that means is it helps you to isolate applications one from another, so you can configure your application without caring about makeing some other application within the cluster stop working. You can learn more about [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) in Kubernetes documentation. Let's create the namespace using the command:
```kubernetes
kubectl create namespace demo
```

## PODs
PODs are the smallest deployable units of computing that you can create and manage in Kubernetes.

A POD (as in a pod of whales or pea pod) is a group of one or more containers, with shared storage/network resources, and specifies how to run the containers. You can learn more about PODs in Kubernetes (documentation)[https://kubernetes.io/docs/concepts/workloads/pods/], this definition was taken from there.

# YAML
As we move forward you are going to see a different file extension called YAML that can be .yaml or .yml extension. These kinds of files are commonly used for configuration files and it is the standard to write configuration files for Kubernetes, you can also use JSON but you will realize that for this kind of work YAML works very well.

# Kubernetes YAML Basics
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

### YAML explanation

1. At the beginning we are defining the resource and its metadata as explained previously
2. Then starts the *spec* configuration block where we are defining the container *name* and *image* that will be used to create the container
3. Not every YAML has a spec configuration block as you will see in the future

## Listing resources
Kubernetes offers the *get* command to list resources, you can use this to list every kind of resource as long as you know the name.
So to list the POD that was create we can use the command:
```kubernetes
kubectl get pods -n demo
```

If you don't specify the target namespace using *-n* attribute, the default will be *default*. Give it a try and execute:
```kubernetes
kubectl get pods
```

If you want to list all resources regardless namespace you can use the --all-namespaces attribute like:
```kubernetes
kubectl get pods --all-namespaces
```

## Services
Kubernetes has its own network, that means every POD you create wont be available outside of Kubernetes network unless you create a Service to expose it. There are different kinds of Services each one with specific characteristics, you can learn more about services in Kubernetes [documentaiton](https://kubernetes.io/docs/concepts/services-networking/service/).

## Create a Service to expose web-server POD
Now we are going to open a text editor and create service.yaml in the Demo directory that was created previously in this training with the following content:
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
Save the file as service.yaml and execute the command within the demo directory to create the service:
```kubernetes
kubectl create -f .\service.yaml
```

### YAML explanation

1. At the beginning we are defining the resource and its metadata as explained previously
2. Then starts the *spec* configuration block where we are defining:
  - **selector**: We are defining that this service will expose every container with the label *web-server*
  - **ports**: This configuration block contains instructions to configure port
3. At the end we have the *type* that is *NodePort*, that means the identified PODS will have an specific port that accepts external traffic and redirects it to the container
  - Kubernetes works with a specific port range for type *nodePort* that is from 30000 to 32767 you can read more about it in the (documentation)[https://kubernetes.io/docs/concepts/services-networking/service/#nodeport].

## Access web-server POD
First, we need to find out the Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address using the command:
```
ipconfig
```
So we can access the web-server using the url http://[IP Address]:30888

## Describing resources
If you want to inspect a resource, you can use the *describe* command in the desired resource like:
```kubernetes
kubectl describe pod web-server -n demo
```
or
```kubernetes
kubectl describe service ws-service -n demo
```

## Deleting resources
To delete a service, you can execute the command:
```kubernetes
kubectl delete service ws-service -n demo
```
or
```kubernetes
kubectl delete -f .\service.yaml
```

And to delete a POD you can use the command:
```kubernetes
kubectl delete pod web-server -n demo
```
or
```kubernetes
kubectl delete -f .\pod.yaml
```

You can also delete a namespace. Just keep in mind that it will delete all resources within the namespace