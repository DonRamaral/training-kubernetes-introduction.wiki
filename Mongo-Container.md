Previously we have learned what are Images and how we can use it to run Containers, we also have create a Nginx Web Application Server Container, that by the is the same Base Image we are going to use to host our demo Angular App.

Now we are going to create our Database that will be [Mongo](https://hub.docker.com/_/mongo) where we are going to store the Votes for each question.

So, first things first lest pull Mongo Image using
```docker
docker pull mongo
```
You are not obligated to pull an image before you create your container, if you don't have the image locally docker will pull it for you automatically.

Then we are going to create our Mongo Container using
```docker
docker run --name mongo -it -d --restart always -p 27017:27017 mongo
```
You can see the *-it* attribute that instructs the container to Keep STDIN open even if not attached, that is because this container provides a manner to access its command line and execute commands

If everything went well you know have a Mongo Container up and running, so lets access it
```docker
docker exec -it mongo bash 
``` 
This command redirects our console to bash STDIN mongo's container

The fallowing commands are going to execute mongo CLI and create a new Database called *Demo*, a Collection called *Users* insert some users and select it all
```
mongo
use Demo
db.Users.insert({name: 'Jhon'})
db.Users.insert({name: 'Mary'})
db.Users.find(users => true)
```