# Summary
So far, we have learned a lot of new stuffs related to Containers and Docker itself, now it is time to use this knowledge to set up the Demo App running in your local machine.

## Architecture
The project is very simple, it is a Vote App where you can register a question and users can anonymously vote "yes" or "no" as an answer to the question. The Web UI was create using Angular 8 and the Web API using .Net Core that persists data in a Mongo instance.

The next steps are going to guide you through the configuration steps to run the application, good luck!

## Configure Mongo instance

### Pull Image
So, first things first lest pull [Mongo](https://hub.docker.com/_/mongo) Image using from Docker Hub using the command:
```docker
docker pull mongo
```

### Create Mongo container
To create Mongo container execute the command
```docker
docker run --name mongo -it -d --restart always -p 27017:27017 mongo
```
Parameter list:
-**-it**: For interactive processes (like a shell), you must use **-i -t** together in order to allocate a tty for the container process. **-i -t** is often written **-it**
-**-d**: Run container in background and print its ID.
-**--name: Container name.
-**-p: Publish a container's port(s) to the host, what is at left from : is how you access it from your host machine and at right is the port docker uses internally in that container. You can have this parameter repeated multiple times.
-**mongo**: the last thing you type is the image:tag you want to use.

You can see the -it attribute that instructs the container to Keep STDIN open even if not attached, that is because this container provides a manner to access its command line and execute commands

If everything went well you know have a Mongo Container up and running, so lets access it

docker exec -it mongo bash 
This command redirects our console to bash STDIN mongo's container

The fallowing commands are going to execute mongo CLI and create a new Database called Demo, a Collection called Users insert some users and select it all

mongo
use Demo
db.Users.insert({name: 'Jhon'})
db.Users.insert({name: 'Mary'})
db.Users.find(users => true)

---------------------------------------------------------------------- 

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
There is one more thing, this Angular app gets the API URL from [app.config.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and we need to update its value to the one where we are going to publish our API, to do that we can use the [docker cp](https://docs.docker.com/engine/reference/commandline/cp/) command, so that you can copy a file from your local machine to a container folder. So, create a new app.config.json file and replace its url to *http://localhost:8086* then move the console to the directory where it is and run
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
docker run --name api -d -it --env ALLOWED_ORIGIN=http://localhost:8085 -p 8086:80 vote-api
```

if we take a look at [appsettings.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) there is *ConnectionString* pointing to localhost. It will not work inside docker network as localhost points to the container itself, we need to update the localhost by the IP address of the Network Adapter we are using with docker, that means we need to run 
```
ipconfig
```
Then get the Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address, once you know it we are going to redirect our console to the api container with the command
```docker
docker exec -it api bash
```
This command redirect our terminal to api container terminal STDIN bash, it is only possible because the BASE IMAGE we used to create its container allows to do that, it is pre-configured.

If we execute the command
```
ls -li
```

Now I am going to show you something you **will not** do in the real world, but it is good to know that you can. So, a container that is based on linux provides the capability to execute Linux commands, the base image we use offers the linux package manager *apt-get*, so we are going to install *vim* that is a Linux text editor and update our file, execute the fallowing commands
```
apt-get update
apt-get install vim
```

Once we have *vim* installed we can edit the [appsettings.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) using the command
```
vim appsettings.json
```

Before we start writing things we need to press the key **i** that tells vim we want to edit that text file, then we can use the arrow keys to move until the place we want to edit, go to ConnectionString and replace *localhost* by the IP Address we got previously.

Once you finish the edditing you can pres *Esc* that we exit from insert mode (edit mode) and then type *:wq!* that tells *vim* to write (save) and quite.

If you have done something wrong you can always type *Esc* and then type *:q!*, so you quit without save.

As I told you, it is not something you should do in production environment but it is always good to know what are you options right?!

To quit the container terminal type
```
exit
```

Don't forget to restart the container so .Net can load the new settings
```
docker restart api
```