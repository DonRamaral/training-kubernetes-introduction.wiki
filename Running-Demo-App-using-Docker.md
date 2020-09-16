The demo application is composed by two projects, the first one is the stateless-app that is an Angular application and the second one is the stateless-api that is a .Net Core Web API application.

So, lets plan our deploys, the first thing we are going to notice is that the Angular App contains a configuration file that can be find [here](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and contains the port where we will find the api running.

The .Net Core Web API application also container a configuration file that ca be find [here](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) and contains instructions to access Mongo, besides that the application needs an environment variable named ALLOWED_ORIGIN where we are going to provide the Angular APP url.


## Deploy Angular App

In the [root folder] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-app) of our Angular App we are going to find a [Dockerfile](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/Dockerfile) containing instruction to docker create the Image of our application.

So, move your console to the root folder and execute the command
```docker
docker build -t vote-app .
```
It is going to take a while to finish this command, but at the end there will be a Docker Image with all the necessary files to run the Angular Application.

Now we have the Image lets create a container
```docker
docker run --name app -d -p 8085:80 vote-app
```
There is one more thing, this Angular app gets the API URL from [app.config.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and we need to update its value to the one where we are going to publish our API, to do that we can use the [docker cp](https://docs.docker.com/engine/reference/commandline/cp/) command, so that you can copy a file from your local machine to a container folder. So, create a new app.config.json file and replace its url to *http://localhost:80366* then move the console to the directory where it is and run
```
docker cp .\app.config.json app:/usr/share/nginx/html/assets/config
```
The above command is copping an app.config.json into a container named *app* within the directory */usr/share/nginx/html/assets/config*


## Deploy .Net Core Web API

In the [root folder] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-api/Voter.Api) of our .Net Core Web API we are going to find a [Dockerfile](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/Dockerfile) containing instruction to docker create the Image of our application.

So, move your console to the root folder and execute the command
```docker
docker build -t vote-api .
```
It is going to take a while to finish this command, but at the end there will be a Docker Image with all the necessary files to run the .Net Core Web API application.

Now we have the Image lets create a container
```docker
docker run --name api -d -it --env ALLOWED_ORIGIN=http://localhost:44365 -p 44366:80 vote-api
```

if we take a look at [appsettings.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) there is *ConnectionString* pointing to localhost. It will not work inside docker network as localhost points to the container itself, we need to update the localhost by the IP address of the Network Adapter we are using with docker, that means we need to run 
```
ipconfig
```
Then get the Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address, once you have it **replace** the localhost value by the IP Address.

Instead of build a new image we are going to use the [docker cp](https://docs.docker.com/engine/reference/commandline/cp/) command, so that you can copy a file from your local machine to a container folder, move the console to the directory where is the new appsettings.json and run
```
docker cp .\appsettings.json api:app/
```
The above command is copping a appsettings.json to a container named *api* within the directory *app/*

Don't forget to restart the container so .Net can load the new settings
```
docker restart api
```