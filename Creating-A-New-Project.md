
To create a new project and add Spring Lemon to it, follow the steps as below.

## Create a new Spring Boot project

There are multiple ways to create a new Spring Boot project. If you are using _Spring Tool Suite (STS)_, you can use  the _Spring Starter Project Wizard_, which is available at _File -> New -> Spring Starter Project_. Fill in the following data there:

* Name: The name of your application, e.g. `lemon-demo`
* Type:	`Maven Project` (Or you can choose gradle as well)
* Packaging: `Jar`
* Java Version: `1.8`
* Boot Version: `1.3` (IMPORTANT: Any other version of Spring Boot will not be compatible with Spring Lemon)
* Group: The group name, e.g. `com.naturalprogrammer.spring`
* Artifact: The artifact name, e.g. `lemon-demo`
* Description: A one line description about your application
* Package Name: Could be something like `com.naturalprogrammer.spring.lemondemo`
* Styles: Select whatever dependencies you need in your project, e.g. `Web` and `JPA`

Then, click _Next_, and then _Finish_ to create the project.

## Add Spring Lemon

Now that your new project is created, let's add Spring Lemon to it.

### Add it as a dependency

If you are using Maven, add this to your dependency section:

``` xml
<dependency>
    <groupId>com.naturalprogrammer.spring</groupId>
    <artifactId>spring-lemon</artifactId>
    <version>0.7.1</version>
</dependency>
```

If you are using gradle, add the equivalent lines in your build configuration file.

Spring Lemon is a standard maven JAR, and so this should be enough to add it to your project. But it's not yet hosted at the central maven repository, and hence your project will not be able to find the JAR. So, move on to the next step.

### Import Spring Lemon project



Once it is hosted in the central repository, 