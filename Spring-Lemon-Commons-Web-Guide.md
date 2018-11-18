## Under construction ..

`spring-lemon-commons-web` includes _spring-lemon-commons_, and adds Spring MVC (non-reactive web) application development features, which are discussed below.

## Suffixing JSON responses with ")]}',\n"

To prevent some JSON attacks, many APIs like to suffix all their JSON responses with `)]}',\n`. Spring Lemon will do that for you if you just provide a property `lemon.enabled.json-prefix`, e.g. add this to your application.properties:
```
lemon.enabled.json-prefix=true
```
## Exception Handling

The `com.naturalprogrammer.spring.lemon.commonsweb.exceptions` package contains classes that catch exceptions and then delegate the handling to the `spring-lemon-exceptions` module. Specifically, it has a controller advice, as well as overridden ErrorAttribute and ErrorController classes. Refer [this](https://www.naturalprogrammer.com/courses/332639/lectures/5397631) for a detailed discussion.