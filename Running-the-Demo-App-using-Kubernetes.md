# Summary

Now we are familiar with what are POD and Services we can start learn some other concepts in order to deploy our Demo application. Before we proceed I must tell you that production environments uses other techniques to deploy applications on Kubernetes clusters and what we are about to do is focused on learning the basics and how to handle specific scenarios. good luck!

## Configure Mongo POD

We need to create a POD running mongo, that means we are going to write down the mongo.yml file in our Demo directory as we did in the previous samples:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mongo-db
  namespace: demo
  labels:
    kind: database
spec:
  containers:
    - name: mongo-instance
      image: mongo
      ports:
        - containerPort: 27017
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\mongo.yaml
```

### Exposing Mongo POD
As this pod needs to be accessed by the back-end, we are going to expose it creating the db-service.yaml in the Demo directory with the fallowing content:
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    kind: database
  name: db-service
  namespace: demo
spec:
  ports:
  - port: 27017
    protocol: TCP
    targetPort: 27017
  selector:
    kind: database
  type: ClusterIP
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\db-service.yaml
```

### Access Mongo container
Kubenetes also provides a manner to access a container that is using the [exec](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#exec) command:
```kubernetes
kubectl exec --stdin --tty mongo-db -n demo -- /bin/bash
```
Parameter list:
- **exec**: Execute a command in a container.
- **--stdin**: Pass stdin to the container.
- **--tty**: Stdin is a TTY.
- **-n**: Namespace where the pods is
- **-- /bin/bash**: What comes after *--* is the command you want to execute, in this case we are asking to be redirected to */bin/bash*

### Create data

Once again, the fallowing commands are going to execute mongo CLI and create a new Database called Demo, a Collection called Users insert some users and select it all:
```
mongo
use Vote
db.Questions.insert({text: 'Do you want to learn about NoSQL databases?', yes: 0, no: 0})
db.Questions.insert({text: 'Do you know what is a Docker Image?', yes: 0, no: 0})
db.Questions.find(questions=> true)
```

## Deploying the Web UI Angular App (stateless-app)

I am assuming you have built the image from previous exercise, if you don't, click [here](https://github.com/DonRamaral/training-kubernetes-introduction/wiki/Running-the-Demo-App-using-Docker#deploying-the-web-ui-angular-app-stateless-app) and fallow the instructions.

So, before we create the POD a need to introduce a new resource that is [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/), read the documentation for more info. What you need to learn for now is that we are going to use it to replace our config files, so that we don't need to to manually move files manually.

### Creating ConfigMaps
Now we are going to create a app-config.yaml file in the Demo directory with this content:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: demo
data:
  app.config.json: '{
    "apiUrl": "https://[Kubernetes IP Address]:30366"
}'
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\app-config.yaml
```

**Note**: Don't forget to replace the **[Kubernetes IP Address]** by Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address.

### Configure Angular App (stateless-app) POD
Now I will introduce you to a technique were we create a new POD with a volume, that is a directory within a POD and then use this volume to replace a file within a container, so we are going to create the app.yaml file with this content:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: demo
  labels:
    kind: front-end
spec:
  containers:
    - name: vote-app
      image: vote-app:v1
      imagePullPolicy: IfNotPresent
      volumeMounts:
        - name: config-vol
          mountPath: /usr/share/nginx/html/assets/config/app.config.json
          subPath: app.config.json
  volumes:
    - name: config-vol
      configMap:
         name: app-config
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\app.yaml
```

### Expose Angular App (stateless-app) POD
Previously we have learned that pods exposes containers within Kubernetes internal network, if we don't we are learning now. As this pod will hosts the front-end container, we are going to expose it creating the app-service.yaml in the Demo directory with the fallowing content:
```yaml
apiVersion: v1
kind: Service
metadata:
    name: app-service
    namespace: demo
spec:
    selector:
        kind: front-end
    ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      name: http
      nodePort: 30365
    type: NodePort
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\app-service.yaml
```

## Deploying the .Net Core Web API (stateless-api/Voter.Api)

I am assuming you have built the image from previous exercise, if you don't, click [here](https://github.com/DonRamaral/training-kubernetes-introduction/wiki/Running-the-Demo-App-using-Docker#deploying-the-net-core-web-api-stateless-apivoterapi) and fallow the instructions.

### Creating ConfigMaps
Now we are going to create a api-config.yaml file in the Demo directory with this content:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: demo
data:
  appsettings.json: '{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "VoteDatabaseSettings": {
    "QuestionsCollectionName": "Questions",
    "ConnectionString": "mongodb://db-service:27017",
    "DatabaseName": "Vote"
  }
}'
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\api-config.yaml
```

**Note**: Note that we are using the service name as the mongo connection string "mongodb://db-service:27017", you can do it whenever you have PODs execution requests straightforward to other PODs. Because they know each other through Kubernetes network, it wouldn't work if for example you try to use the same approach to establish communication between front-end app and back-end app, because one runs in client local machine and other in Kubernetes.

### Configure .Net Core Web API (stateless-api/Voter.Api)
We are going to create the POD and once again we are going to mount a volume where the appsettings.json will be placed within the POD and replace the container file. Create a api.yaml file in the Demo directory with the content:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  namespace: demo
  labels:
    kind: back-end
spec:
  containers:
    - name: vote-api
      image: vote-api:v1
      imagePullPolicy: IfNotPresent
      volumeMounts:
        - name: config-vol
          mountPath: /app/appsettings.json
          subPath: appsettings.json
      env:
        - name: ALLOWED_ORIGIN
          value: http://[Kubernetes IP Address]:30365
  volumes:
    - name: config-vol
      configMap:
         name: api-config
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\api.yaml
```

**Note**: Don't forget to replace the **[Kubernetes IP Address]** by Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address.

### Expose .Net Core Web API (stateless-api/Voter.Api) POD
As this pod will hosts the back-end container, we are going to expose it creating the api-service.yaml in the Demo directory with the fallowing content:
```yaml
apiVersion: v1
kind: Service
metadata:
    name: api-service
    namespace: demo
spec:
    selector:
        kind: back-end
    ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      name: http
      nodePort: 30366
    type: NodePort
```
And then we can execute the create command:
```kubernetes
kubectl create -f .\api-service.yaml
```

## Explain

In case you are curious about some parameter or configuration, Kubernetes offers the *explain* command to help you with that.
Its usage is very simple, you need to specify the path of what you want to know, lets say that you want to know more about what is a *volumeMounts*, you just execute the command:
```kubernetes
kubectl explain pod.spec.containers.volumeMounts 
```

or you want to now what is a networkPolicy so you can find the documentation and learn how to use it
```kubernetes
kubectl explain networkPolicy 
``` 