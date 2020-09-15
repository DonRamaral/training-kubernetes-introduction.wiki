# Concepts

Now you know what is a container and that Docker is flavor of container, we need to understand how we can use containers.

So, to make a long story short a container is a manner package software and when we use a container to do so we are packaging only our application and its dependencies.

We can create applications that uses multiple container that interact between each other and various different scenarios, so as long as we have docker installed in a computer, the Docker Engine will take care of it for us, of course we always need to configure something right?!

Where do we start? [dockerhub](https://hub.docker.com/) is a public and private (as long as you pay) image repository with hundred thousands images that you can use to build your application. If you take a look at [Docker overview](https://docs.docker.com/get-started/overview/#docker-objects) you can find the Image definition.

So, Images are the starting point to package your application, you can create your own or use a BASE Image to start.

## Getting familiar with

Docker Hub is what we know as a registry, you can have your own registry running locally or in the main Cloud Providers.

To download (pull) and image from docker hub to your machine you can use the command:
```docker
docker pull [image-name]:[image-tag]
```
Tags are very important to differentiate Images no only in terms of version but also how they are build, when you don't specify the tag you get the *latest* tag.

So, here we are going to pull an specific version of [Nginx](https://hub.docker.com/_/nginx) that is a Web Application Server built to run using alpine Linux distribution
```docker
docker pull nginx:1.17.1-alpine
```