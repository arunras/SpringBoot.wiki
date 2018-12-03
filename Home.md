## Why Spring Boot?
**Spring Boot** is a framework that bootstraps a Java Application without XML configuration that come with a typical Spring Framework. With **Spring Boot**, we can create an application that bundles all dependencies and its servlet container so it doesn't require a traditional `WAR` deployment.

Spring Boot Features:
* Auto-Configuration
* Standalone
* Opinionated

## Why Spring Boot?
* Rapid application development
* Removes much of the boilerplate code of just getting an app and run
* Cloud native ready but runs in traditional environment

## Key Components Covered
* Embedded Tomcat application server
* Auto-config and component scanning in an appropriate application context
* Automatic servlet mappings
* Embedded databases and DML/DDL
* Hibernate EntityManager and dialect
* Controller mappings
* All components set to scan via Annotations

## @SpringBootApplication
```java
SpringApplication.run(App.class, args)
```

## Auto-Configuration
**Auto-Configuration** attempts to automatically configure Spring Application based on the dependencies you have added.