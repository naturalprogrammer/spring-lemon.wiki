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

`ErrorResponse` is the DTO that represents the error response that you see at the top of this page. It looks as below:
```java
public class ErrorResponse {
	
	private String exceptionId;
	private String error;
	private String message;
	private Integer status;
	private Collection<LemonFieldError> errors;

        ...
}
```
### LemonFieldError

Noticed `Collection<LemonFieldError>` in the ErrorResponse above?  It contains a collection of all the individual errors. It looks as below:

```java
public class LemonFieldError {
	
	// Name of the field having error. Null in case of a global form level error. 
	private String field;
	
	// Error code. Typically the I18n message-code.
	private String code;
	
	// Error message
	private String message;

        ...
}
```
## Exception handlers

To translate an exception to an ErrorResponse, spring-lemon-exceptions would use an _exception handler_. Exception handlers are classes inheriting `AbstractExceptionHandler`. One exception handler translates one particular exception type. So, you will one exception handler per exception type your application would throw. Spring Lemon already comes with a collection of built-in exception handlers, and you can easily add your own handlers by extending AbstractExceptionHandler or one of its subclasses.
