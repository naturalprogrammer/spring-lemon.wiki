`spring-lemon-exceptions` library translates exceptions that occur when processing requests into standard error responses.

For example, when a `ConstraintViolationException` is thrown in your application due to a user inputting some invalid data, it would respond with the following `422` response:

```json
{
    "exceptionId": "ConstraintViolationException",
    "error": "Unprocessable Entity",
    "message": "Validation Error",
    "status": 422,
    "errors": [
        {
            "field": "user.captchaResponse",
            "code": "{com.naturalprogrammer.spring.wrong.captcha}",
            "message": "Looks like you are a robot! Please try again."
        },
        {
            "field": "user.password",
            "code": "{com.naturalprogrammer.spring.blank.password}",
            "message": "Password needed"
        }
    ]
}
```
As we'll see in this guide, spring-lemon-exceptions is quite extensible and customizable to easily take care of sophisticated exception handling and validation needs.

## Adding to your Spring Boot project

Add the following to your *pom.xml* (or the equivalent to *build.gradle*):

```xml
<dependencies>

    <dependency>
        <groupId>com.naturalprogrammer.spring-lemon</groupId>
        <artifactId>spring-lemon-exceptions</artifactId>
        <version>${spring-lemon.version}</version><!-- See https://github.com/naturalprogrammer/spring-lemon/releases for the latest release -->
    </dependency>   
    ...
</dependencies>

<repositories>

    <repository>
        <id>naturalprogrammer</id>
        <url>https://naturalprogrammer.github.io/mvn-repository</url>
    </repository>
    ...
</repositories>

```
## Building Blocks
You don't need to learn its internals to be able to use spring-lemon-exceptions, but knowing a few details will make you feel home when extending or customizing it. So, let's discuss those.

### ErrorResponse
