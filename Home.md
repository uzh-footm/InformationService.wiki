### Dropwizard

To develop this microservice we have used Dropwizard framework. Dropwizard is an open source Java framework for developing ops-friendly, high-performance RESTful backends. Dropwizard provides best-of-breed Java libraries into one embedded application package
### Dropwizard advantages
Some of main advantages and reasons why we choose Dropwizard framework to develop this web application are the following: a Java framework Out-of-the-box support for configuration, application metrics, logging, operational tools, templating, and much more. You can also do rapid prototyping Ops-friendly, Very modular, Develops high-performance RESTful web services, it supports many open source and independent libraries.

### Swagger API documentation 
In the picture below can be found all of the REST endpoint of the application. For further information about the response and requests please look at the swagger API documentation on this link https://app.swaggerhub.com/apis/uzh-footm/informationService/1.0.0

![REST end points](https://i.imgur.com/vDvsfR7.png)

### Testing

In order to ensure that we have a fully working web application we have tested each part of the application using dropwizard-testing module to test resource classes, representation classes, serialization, deserialization, client implementation.


### CI

Travis CI is used for continuous integration, it does the following jobs.

    Building
    Testing
    Pushing the docker image to docker registry (docker image is built using the maven-Spotify plugin)
    Pushing the Javadoc to Github pages ( https://uzh-footm.github.io/InformationService/ )
    Pushing the code or analysis to sonarCloud
    Integrated with coveralls