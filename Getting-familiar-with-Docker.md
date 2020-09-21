# Summary

Containers allow us to package our software in a lightweight manner, because our packages will contain only what it is needed to run our software. That is the software itself and its dependencies. It also allows us to maximize resource utilization from our servers differently from Virtual Machines. We won’t allocate memory and CPU to docker, we will just install docker and consume those resources from it. You can also take the benefit of both worlds using docker containers in Virtual Machines, Docker Desktop for Windows does this for us and that is how it allows us to create windows and Linux containers.

So, before we proceed, install [Docker Desktop for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows).

## Docker Images

To create your own container you will need a BASE Image or you can create your own image from scratch. For this training we are going to use Images from [Docker Hub](https://hub.docker.com/) which is a public and private Image Repository with hundreds of thousands of images that we can use to build applications. You can take a look at [Docker overview](https://docs.docker.com/get-started/overview/#docker-objects) to find the Image definition.

It is important to know that [Docker Desktop for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows) requires you use a Docker Hub](https://hub.docker.com/) account to start using its images. So, enter in Docker Hub web site and create your account, after that right click in docker icon that appears in your task bar and select the sign-in option to provide your credentials.

## First commands

Once everything is up and running properly as mentioned in the previous section, you should be able to use *docker* CLI to interact with docker.
Checkout your docker version using the command:
```docker
docker --version
```

### Downloading an Image

To download an image we need to use the [docker pull](https://docs.docker.com/engine/reference/commandline/pull/) command where we need to specify the image name and tag as the following *docker pull [image-name]:[image-tag]*. You don't need to download an image beforehand every time you want to create a new container, Docker Engine will identify whether or not you have the image and pull it for you.

**Note:** Tags are important to differentiate images, not only in terms of version but also how they were built. If you don't specify the tag the *latest* tag will be applied.

Now you are a specialist in docker, let's pull lets pull a specific version of [Nginx](https://hub.docker.com/_/nginx), a very famous Web Application Server that is the same image we are going to use in our future Demo. To do so, execute the command:
```docker
docker pull nginx:1.17.1-alpine
```

### Run my first container

Let's use the image we just pulled and execute the [docker run](https://docs.docker.com/engine/reference/run/) command to start a new Container running that image.
```docker
docker run -d --name web-server -p 8080:80 nginx:1.17.1-alpine
```
Parameters list:
- **-d**: Run container in background and print its ID.
- **--name**: Container name.
- **-p**: Publish a container's port(s) to the host, what is at left from : is how you access it from your host machine and at right is the port docker uses internally in that container. You can have this parameter repeated multiple times.
- **nginx:1.17.1-alpine**: the last thing you type is the *image:tag* you want to use.

Access your container in http://localhost:8080 to see Nginx working.

To know more about docker run parameters you can run the command:
```docker
docker run --help
```

### List running containers
To list running containers you can use the command:
```docker
docker ps
```

### Removing containers
To remove a container you first need to stop it then you can remove it, achieve this using the commands:
```docker
docker stop web-server
docker rm web-server
```

## Creating my own Image

As I said previously we can create images from Scratch or use a BASE images, in this case we are going to use the same nginx:1.17.1-alpine images, but instead of redirecting the user to Nginx page we are going to redirect to our own image.

Before we begin create a new directory in your machine called *DEMO* and move your console to this directory. Execute the following command to create our new index.html file:
```
echo "My own docker Image" >> index.html
```

### Dockerfile
Docker knows the steps to create your image using a Dockerfile. It is a plain text file with no extension where we provide instructions to create our image. You can find more information in [Dockerfile reference](https://docs.docker.com/engine/reference/builder/), for now we are going to create a new file with the following content and save in the *DEMO* directory as Dockerfile. The content of the file is:
```Dockerfile
FROM nginx:1.17.1-alpine
COPY index.html /usr/share/nginx/html
```
Instruction list:
- **FROM**: Inform what is the BASE IMAGE
- **COPY**: copy file *index.html* that is in the same directory where we are executing the command to */usr/share/nginx/html* directory within the container.

In this case the */usr/share/nginx/html* is where Nginx will redirect us when we perform a request to port 80.


### Build Image
The (docker build)[https://docs.docker.com/engine/reference/commandline/build/] command is used to create our image, so execute the command:
```docker
docker build -t nginx:custom .
```
Parameter list:
- **-t**: It is the name:tag you want to create to your image
- **.**: Instructs docker that the Dockerfile is in the same directory we are executing the command, otherwise you can specify the full path of the Dockerfile

### List Images
You can list your images using the [docker images](https://docs.docker.com/engine/reference/commandline/images/) command as following:
```docker
docker images
```

### Remove Images
You can also remove an image using [docker rmi](https://docs.docker.com/engine/reference/commandline/rmi/) as following:
```docker
docker rmi nginx:custom
```

### Create a new container using my own Image

[Remove](https://github.com/DonRamaral/training-kubernetes-introduction/wiki/Getting-familiar-with-Docker#removing-containers) the old web-server container before executing this command, then create a new container using the image we just created:
```docker
docker run -d --name web-server -p 8080:80 nginx:custom
```
Again, you can access your web-server at http://localhost:8080
 