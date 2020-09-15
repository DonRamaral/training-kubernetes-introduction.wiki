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
docker run -d --name app -p 44365:80 vote-app
```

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

