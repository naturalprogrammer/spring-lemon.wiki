# Introduction

This guide covers Spring Lemon `1.0.0.M1`. For earlier version, refer [this guide](https://www.gitbook.com/book/naturalprogrammer/spring-lemon-getting-started).

## What is Spring Lemon
_Spring Lemon_ is a library containing the essential configurations and code needed for developing REST services using Spring Framework and Spring Boot. It also contains a production-grade, extensible user module having features like sign up, sign in, social signup/in, stateless JWT token authentication, verify email, update profile, forgot password, change password, change email, captcha validation etc..

You can know more about Spring Lemon [here](https://github.com/naturalprogrammer/spring-lemon).

## About this guide
In this guide, we are going to walk through developing an example RESTful JSON Web Service using Spring Lemon. The finished application would be similar to the [Lemon Demo](https://github.com/naturalprogrammer/lemon-demo) application. For seeing it in action, you can use the [Demo Angular 1.x front-end](https://github.com/naturalprogrammer/lemon-demo-angular1) application.

## Prerequisites
To follow this guide, you must have some prior knowledge of Spring Framework’s Dependency Injection, Java configuration, Boot, MVC, Security and Spring Data JPA. These are well covered in module I, II and III of our [Spring Framework Rapid Tutorial For Real World Development](http://www.naturalprogrammer.com/spring-tutorial/) course.

## Getting updates
Spring Lemon is a highly active project, and so is this guide. Do [subscribe](https://gumroad.com/naturalprogrammer) to receive updates!

## Help and Support
1. Links to documentation and resources are available [here](https://github.com/naturalprogrammer/spring-lemon#documentation-and-resources).
1. Community help is available at [stackoverflow.com](http://stackoverflow.com/questions/tagged/spring-lemon), under the `spring-lemon` tag. Do not forget to tag your questions with `spring-lemon`.
1. [Submit an issue](https://github.com/naturalprogrammer/spring-lemon/issues) for any bug or enhancement in Spring Lemon or in this guide. Please check first that the issue isn't already reported earlier.
1. Training and professional help is provided by [naturalprogrammer.com](http://www.naturalprogrammer.com/).

# Creating A New Project
Follow these steps to create a new project and add Spring Lemon to it.

## 1. Create a new Spring Boot project
Create a new Spring Boot project using your favorite method. If you are using Spring Tool Suite (STS), you can use the Spring Starter Project Wizard, which is available at _File -> New -> Spring Starter Project_.

Fill in the following data there:

* _Name_: The name of your application, e.g. `lemon-demo`
* _Type_: `Maven` Project (Or gradle)
* _Packaging_: `Jar`
* _Java Version_: `1.8`
* _Group_: The group name, e.g. `com.naturalprogrammer.spring`
* _Artifact_: The artifact name, e.g. `lemon-demo`
* _Description_: A one line description about your application
* _Package Name_: Could be something like `com.naturalprogrammer.spring.lemondemo`
* _Boot Version_: Choose a version later than or equal to 2.0.0.RELEASE. We have tested it with 2.0.0.RELEASE.
* _Dependencies_:
    * _Database_: Say `HSQLDB` in-memory database for this demo (but you can very well choose `MySQL` or whatever you want)
    * _Core_: Optionally `DevTools`
    * No need to include `Security`, `JPA`, `Mail` and `Web`; those would be transitively included by Spring Lemon.

Leave other fields to defaults.

## 2. Add Spring Lemon Dependency
Add to your pom.xml (or build.gradle) the following repository and dependency:
``` xml
<repositories>
  ...
  <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
    ...
    <dependency>
        <groupId>com.naturalprogrammer</groupId>
        <artifactId>spring-lemon</artifactId>
        <version>1.0.0.M1</version><!-- See https://github.com/naturalprogrammer/spring-lemon/releases for latest release -->
    </dependency>
<dependencies>
```
# Configuring Spring Lemon

Now that we have added Spring Lemon to our project, time to configure it.

## Setting up `application.yml`

Rename `application.properties` inside your `src/main/resources` folder to `application.yml`, and paste into that the following:
```
# Spring related properties
spring:

  jpa.hibernate.ddl-auto: update
  jpa:
    hibernate:
      use-new-id-generator-mappings: false
  datasource:
    url: jdbc:mysql://localhost:3306/lemon?useSSL=false
    username: lemon
    password: lemon
  security:
    oauth2:
      client:
        provider:
          facebook:
            user-info-uri: https://graph.facebook.com/me?fields=email,name,verified 
        registration:
          google:
            client-id: 1011974249454-6gq0hr01gqh3cndoqnss5r69tkk2nd84.apps.googleusercontent.com
            client-secret: saDA6Cj60wipncFM-hzBD-C6
          facebook:
            client-id: 1234020186718741
            client-secret: 0c0abaf685a83e879e8e48b1167c96ab

logging:
  level:
    root: INFO
    org.springframework: INFO
    org.springframework.security.oauth2.client: DEBUG
    com.naturalprogrammer: DEBUG
  #file: D:\\tmp\\dev-log.txt

lemon:

  # First ADMIN user
  admin:
    username: admin@example.com
    password: admin!
    
   # Spring Lemon flags
   # enabled:
      # json-prefix: false
      
  cors:
    # Comma separated values of CORS allowedOrigins
    # If this property is not given, CORS is not configured
    allowed-origins: http://localhost:9000
    
  recaptcha:
    sitekey: 6LdwxRcUAAAAABkhOGWQXhl9FsR27D5YUJRuGzx0
    secretkey: 6LdwxRcUAAAAADaG0Eo1qkYCco15cnngiBoBt2IO
  
  # An aes-128-cbc key generated at https://asecuritysite.com/encryption/keygen (take the "key" field)
  jwt.secret: 841D8A6C80CBA4FCAD32D5367C18C53B

  # Properties to be passed to client
  shared:
    fooBar: 123...
      
  # JSON serialization settings
  jackson:
    default-property-inclusion: NON_NULL
    
    serialization:
      write-null-map-values: false 
      
    deserialization:
      accept-single-value-as-array: true
  
  devtools:
    # Comment this if you want the app to restart
    # when source code changes
    restart.enabled: false
    livereload.enabled: false

server.servlet.session.persistent: false
```

Notice above the following:

You may like to use a persistent database instead of HSQL. In such case, you'll need to create a database and replace the datasource details with yours. The following is an example Postgres configuration:
# database settings
jpa.hibernate.ddl-auto: create-drop
datasource:
  url: jdbc:postgresql://localhost:5432/lemon
  username: lemon
  password: lemon
The CORS allowed-origins property is needed if you plan to have web clients (e.g. an AngularJS client) hosted cross origin.
By providing recaptcha sitekey and secretkey, we tell Spring Lemon to support Google reCAPTCHA validation. If you don't provide these properties, captcha validation won't be supported. The sitekey and secretkey given above would work only at localhost. You should replace those with your keys in production.
By providing the facebook and google remote OAuth2 resources, we tell Spring Lemon to support google and facebok signup/in. The clientId and clientSecret values given above would work only at localhost. You should replace those with your keys in production.
The application-url property provides the base url of your web front-end (e.g. an AngularJS application). The default value is http://localhost:9000 (so setting it was actually redundant).
The oauth2-authentication-success-url property provides the URL to redirect the user to after successful facebook/google signin. The default value is http://localhost:9000/social-login-success (so, setting it was actually redundant).
remember-me-key: someSecret is needed to provide a secret password for encrypting Spring Security remember-me tokens.
When an application is installed, it's helpful to have its database initialized with an ADMIN user. The lemon.admin.username and lemon.admin.password become the credentials of that first administrator. At application startup, Spring Lemon will check if that user exists. If not, the user will be created, with ADMIN rights.
Sending Emails
Spring Lemon comes with a MailSender service for sending emails. To configure that to use a real mail sending platform like GMail, add the following to application.yml:

spring:
  mail:
    host: smtp.gmail.com
    username: xxxxxx@gmail.com
    password = xxxxxx

    properties:
      mail:
        smtp:
          auth: true
          ssl.enable: true
          socketFactory:
            port: 465
            class: javax.net.ssl.SSLSocketFactory
            fallback: false
The above configuration works with Gmail, provided you have enabled Google 2-step Verification, and the password is an application password. The properties might differ for other services.

If you skip the above configuration, Spring Lemon will just write the email verification and forgot password mails onto the log, which may be fine for a demo.

Spring Lemon flags
Spring Lemon provides some flags to disable certain of its features. Defaults would be fine for most of the applications. But, just to give you an example, if your API is not going to be used in browsers, add the following property to application.yml:

lemon.enabled.json-prefix: false
This will disable the protection against JSON vulnerability.

To know about all the Spring Lemon configuration options and flags, refer the documentation and resources.