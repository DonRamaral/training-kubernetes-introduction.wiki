# Summary
So far, we have learned a lot of new things related to Containers and Docker itself. Now it is time to use this knowledge to set up the Demo App running on your local machine.

## Architecture
The project is very simple, it is a Vote App where you can register a question and users can anonymously vote "yes" or "no" as an answer to the question. The Web UI was create using Angular 8 and the Web API using .Net Core that persists data in a Mongo instance.

The next steps are going to guide you through the configuration steps to run the application, good luck!

## Configure Mongo instance

### Pull Image
So, first things first les't pull the [Mongo](https://hub.docker.com/_/mongo) image we are using from Docker Hub with command:
```docker
docker pull mongo
```

### Create Mongo container
To create a Mongo container execute the command
```docker
docker run --name mongo -it -d --restart always -p 27017:27017 mongo
```
Parameter list:
- **-it**: For interactive processes (like a shell), you must use **-i -t** together to allocate a tty for the container process. **-i -t** is often written **-it**
- **-d**: Run container in background and print its ID.
- **--name**: Container name.
- **-p**: Publish a container's port(s) to the host, what is at left from : is how you access it from your host machine and at right is the port docker used internally in that container. You can have this parameter repeated multiple times.
- **mongo**: the last thing you type is the image:tag you want to use.

### Access mongo container
We will need to access the mongo container to create some data that our application is going to use, to do so execute the command:
```docker
docker exec -it mongo bash
```

### Create data
The following commands are going to execute mongo CLI and create a new Database called Demo. A Collection called Users inserts some users and selects it all
```mongo
mongo
use Vote
db.Questions.insert({text: 'Do you want to learn about NoSQL databases?', yes: 0, no: 0})
db.Questions.insert({text: 'Do you know what is a Docker Image?', yes: 0, no: 0})
db.Questions.find(questions=> true)
```

## Deploying the Web UI Angular App (stateless-app)

In the [stateless-app](https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-app) we are going to find the Dockerfile used to build our image. It is a multi-stage process that I am going to explain really fast:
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
At this stage I am considering you have downloaded the project already, if don't go ahead and do so.

### Build vote-app image
Move you console entry point to [stateless-app] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-app) and execute the command:
```docker
docker build -t vote-app:v1 .
```
Parameter list:
This command is going to take a while to finish, so be patient.

### Create vote-app Container
Once you have the image you can create the container using the command:
```docker
docker run --name app -d -p 8085:80 vote-app:v1
```
At this point you are already familiar with the parameters we are using.

### Updating configuration files
This Angular app fetches the API URL from [app.config.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and we need to update its value to use the url where we are going to publish our API. To do that we can use the [docker cp](https://docs.docker.com/engine/reference/commandline/cp/) command, so that you can copy a file from your local machine to a container folder. 

So, move you console entry to the DEMO directory you have created at the beginning of this course and  **create a new app.config.json** file replacing the url with *http://localhost:8086* then run the command:
```
docker cp .\app.config.json app:/usr/share/nginx/html/assets/config
```
The above command is copying the app.config.json file from your local machine into a container named *app* within the directory */usr/share/nginx/html/assets/config*

## Deploying the .Net Core Web API (stateless-api/Voter.Api)
In the [stateless-api/Voter.Api] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-api/Voter.Api) we are going to find the Dockerfile used to build our image, It is a multi-stage process that I am going to explain really fast:

```dockerfile
FROM mcr.microsoft.com/dotnet/core/aspnet:3.1-buster-slim AS base          # Defines the base image and creates a stage called base
WORKDIR /app                                                               # Moves to a work directory /app 
EXPOSE 80                                                                  # Expose container port 80
EXPOSE 443                                                                 # Expose container port 443

FROM mcr.microsoft.com/dotnet/core/sdk:3.1-buster AS build                 # Defines the base image and creates a stage called build
WORKDIR /src                                                               # Moves to a work directory /src
COPY ["Voter.Api.csproj", ""]                                              # Copies Voter.Api.csproj to the root folder where the container is
RUN dotnet restore "./Voter.Api.csproj"                                    # Execute dotnet restore command
COPY . .                                                                   # Copy everything that is in folder that is running this command to the directory where the container is
WORKDIR "/src/."
RUN dotnet build "Voter.Api.csproj" -c Release -o /app/build               # Execute dotnet build

FROM build AS publish                                                      # Defines the base image and creates a stage called publish
RUN dotnet publish "Voter.Api.csproj" -c Release -o /app/publish           # Execute dotnet publish command

FROM base AS final                                                         # Defines the base image and creates a stage called final
WORKDIR /app                                                               # Moves to a work directory /app
COPY --from=publish /app/publish .                                         # Copy files from publish stage directory /app/publish into .
ENV ALLOWED_ORIGIN http://localhost:4200                                   # Creates and sets an environment variable called ALLOWED_ORIGIN
ENTRYPOINT ["dotnet", "Voter.Api.dll"]                                     # Starts the Voter.Api.dll application
```

### Build vote-api image
Move you console entry point to [stateless-api/Voter.Api] (https://github.com/DonRamaral/training-kubernetes-introduction/tree/master/stateless-api/Voter.Api) and execute the command:
```docker
docker build -t vote-api:v1 .
```
This command is going to take a while to finish, so be patient.

### Create vote-api Container
Once you have the image you can create the container using the command:
```docker
docker run --name api -d -it --env ALLOWED_ORIGIN=http://localhost:8085 -p 8086:80 vote-api:v1
```
At this point you are already familiar with the parameters we are using but **--env** that sets the value of an environment variable to the desired one.

### Updating configuration files
The Web API uses an [appsettings.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json)  to configure the **VoteDatabaseSettings**. Within this property we are going to find a **ConnectionString** attribute that is pointing to *localhost*, it will not work inside docker network as localhost points to the container itself. We need to update the localhost by the IP address of the Network Adapter we are using with docker, that means we need to run:
```
ipconfig
```
Then take notes of the Ethernet adapter vEthernet (KubernetesNAT) or Ethernet adapter vEthernet (DockerNAT) Autoconfiguration IPv4 Address.

Now we are going to access the api container using the command:
```docker
docker exec -it api bash
```

And what I am going to show you know is not practical in the real world, but will put one more technique in your tool set.
As we are using a Linux BASE IMAGE that provides bash for us, we can install programs within the container using Linux package manager *apt-get*, so we are going to install *vim* that is a Linux text editor and update our file, executing the following commands
```
apt-get update
apt-get install vim
```

Once we have *vim* installed we can edit the [appsettings.json](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) that in within our api container using the command:
```
vim appsettings.json
```

To write in a file using vim, you need to press the key **i** that tells vim we want to enter into the INSERT mode, then we can use the arrow keys to move to until the place we want to edit. Go to *ConnectionString* and replace *localhost* with the IP Address we took note of previously.

Once you finish editing you can press *Esc* to exit INSERT mode and then type *:wq!* that tells *vim* to write (save) and quite vim.

**Note:** If you have done something wrong you can always type *Esc* and then type *:q!*, so you quit vim without saving your changes.

Don't forget to restart the container so .Net can load the new settings
```
docker restart api
```