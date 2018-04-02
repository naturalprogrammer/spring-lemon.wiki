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