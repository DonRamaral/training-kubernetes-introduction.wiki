The demo application is composed by two projects, the first one is the stateless-app that is an Angular application and the second one is the stateless-api that is a .Net Core Web API application.

So, lets plan our deploys, the first thing we are going to notice is that the Angular App contains a configuration file that can be find [here](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-app/src/assets/config/app.config.json) and contains the port where we will find the api running.

The .Net Core Web API application also container a configuration file that ca be find [here](https://github.com/DonRamaral/training-kubernetes-introduction/blob/master/stateless-api/Voter.Api/appsettings.json) and contains instructions to access Mongo, besides that the application needs an environment variable named ALLOWED_ORIGIN where we are going to provide the Angular APP url.

