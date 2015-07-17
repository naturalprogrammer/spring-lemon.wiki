To create a new project and add Spring Lemon to it, follow these steps:

## Create a new Spring Boot project

As you know, there are multiple ways to create a new Spring Boot project. If you are using _Spring Tool Suite (STS)_, you can use  the _Spring Starter Project Wizard_, which is available at _File -> New -> Spring Starter Project_. Fill in the following data there:

* _Name_: The name of your application, e.g. `lemon-demo`
* _Type_: `Maven Project` (Or you can choose gradle as well)
* _Packaging_: `Jar` (or `War` if you want War packaging)
* _Java Version_: `1.8`
* _Boot Version_: `1.3` (IMPORTANT: Any other version of Spring Boot will not be compatible with the latest version of Spring Lemon, which is 0.7.1)
* _Group_: The group name, e.g. `com.naturalprogrammer.spring`
* _Artifact_: The artifact name, e.g. `lemon-demo`
* _Description_: A one line description about your application
* _Package Name_: Could be something like `com.naturalprogrammer.spring.lemondemo`
* _Styles_: Select a couple of dependencies for your project, e.g. `Web` and `JPA`

Then, click _Next_, and then _Finish_ to create the project.

## Add Spring Lemon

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

Open a command prompt, go to your workspace (or any other folder you like), and run the following command:
``` cmd
git clone --depth 1 --branch 0.7.1 https://github.com/naturalprogrammer/spring-lemon.git
```
It will create a `spring-lemon` sub-directory and fetch the source code of Spring Lemon into it.

Next, import it into your IDE's workspace. If you are using _STS_, you can use _File -> Import -> Maven -> Existing Maven Project_.

Once it is imported, right click on the project, and then do _Debug As -> Maven Install_ to install it to your local maven repository.

### Clean up your project

If you look at the `pom.xml` files of your project and Spring Lemon, you will see many common dependencies, e.g. `spring-boot-starter-web`. Delete those repetitions from your `pom.xml`. They will anyway be transitively included, because your project depends on `spring-lemon`.

### Add Spring Lemon in your build path

You have already added `spring-lemon` to your `pom.xml`. That is sufficient to get you going. But sometimes you may want to browse or debug Spring Lemon's source code. So, adding it to your build path would be helpful.

To do so, if you are using STS, follow these steps:

1. Right click on your project and click on _Build Path -> Configure build Path_.
1. It will open the _Java Build Path_ wizard. Go to the _Projects_ tab there.
1. Click on the _Add_ button, and add the `spring-lemon` project.