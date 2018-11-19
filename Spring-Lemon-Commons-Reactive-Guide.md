`spring-lemon-commons-reactive` includes _spring-lemon-commons_ and adds Spring WebFlux (reactive web) application development features, which are discussed below.

## Exception Handling

`LemonReactiveErrorAttributes` catches exceptions and then delegate the handling to the `spring-lemon-exceptions` module.

## Security Configuration

The security features provided by this module are quite similar to the [Spring Lemon Commons Web](https://github.com/naturalprogrammer/spring-lemon/wiki/Spring-Lemon-Commons-Web-Guide#security-configuration) module. However, the internal implementation – which can be found in `LemonCommonsReactiveSecurityConfig` – is quite different. A detailed discussion can be found [here](https://www.naturalprogrammer.com/blog/18149/reactive-spring-security-webflux-rest-web-services).

## LemonReactiveAuditorAware

`LemonWebAuditorAware` is the Spring MVC implementation of spring-lemon-commons' AbstractAuditorAware.

## LecrUtils

`LecrUtils` contains a couple of useful utility methods, like `currentUser()`.