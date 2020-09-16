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
- **-it**: For interactive processes (like a shell), you must use **-i -t** together in order to allocate a tty for the container process. **-i -t** is often written **-it**
- **-d**: Run container in background and print its ID.
- **--name: Container name.
- **-p: Publish a container's port(s) to the host, what is at left from : is how you access it from your host machine and at right is the port docker uses internally in that container. You can have this parameter repeated multiple times.
- **mongo**: the last thing you type is the image:tag you want to use.

### Access mongo container
We will need to access the mongo container to create some data that our application is going to use, to do so execute the command:
```docker
docker exec -it mongo bash
```

### Create data
The fallowing commands are going to execute mongo CLI and create a new Database called Demo, a Collection called Users insert some users and select it all
```mongo
mongo
use Vote
db.Questions.insert({text: 'Do you want to learn about NoSQL databases?', yes: 0, no: 0})
db.Questions.insert({text: 'Do you know what is a Docker Image?', yes: 0, no: 0})
db.Questions.find(questions=> true)
```

## Deploying the Web UI Angular App (stateless-app)

In the [stateless-app] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-app) we are going to find the Dockerfile used to build our Image, It is a multi stage process that I am going to explain really fast:
```dockerfile
FROM node:12.7-alpine AS build                                                   # Defines the base image and creates a stage called build
WORKDIR /usr/src/app                                                             # Moves to a work directory /usr/src/app 
COPY package.json package-lock.json ./                                           # Copy the package.json to the directory we just moved
RUN npm install                                                                  # Execute the npm install command so download the packages necessary to run the application
COPY . .                                                                         # Copy everything that is in folder that is running this command to the directory where the container is
RUN npm run build                                                                # builds the application

FROM nginx:1.17.1-alpine                                                         # Defines the base image of the new stage
COPY nginx.conf /etc/nginx/nginx.conf                                            # Copies a nginx.conf we have create to indicate how nginx is going to work to /etc/nginx/ containers directory
COPY --from=build /usr/src/app/dist/stateless-app /usr/share/nginx/html          # Gets all the files that are in build stage within the directory /usr/src/app/dist/stateless-app to the new stage directory /usr/share/nginx/html
```
At this stage I a considering you have downloaded the project already, if don't go ahead and do so.

### Build vote-app image
Move you console entry point to [stateless-app] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-app) and execute command:
```docker
docker build -t vote-app .
```
This command is going to take a while to finish, so be patient.

### Create vote=app Container
Once you have the image you can create the container using the command:
```docker
docker run --name app -d -p 8085:80 vote-app
```
At this point you are already familiar with the parameters we are using.

### Updating configuration files
This Angular app fetches the API URL from [app.config.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and we need to update its value to use the url where we are going to publish our API. To do that we can use the [docker cp](https://docs.docker.com/engine/reference/commandline/cp/) command, so that you can copy a file from your local machine to a container folder. 

So, move you console entry to the DEMO directory you have create at the beginning of this training and  **create a new app.config.json** file replacing the url to *http://localhost:8086* the run the command:
```
docker cp .\app.config.json app:/usr/share/nginx/html/assets/config
```
The above command is copping the app.config.json file from your local machine into a container named *app* within the directory */usr/share/nginx/html/assets/config*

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