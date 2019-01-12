`spring-lemon-commons` is second in the Spring Lemon [module hierarchy](https://github.com/naturalprogrammer/spring-lemon#libraries-hierarchy). It includes [spring-lemon-exceptions](https://github.com/naturalprogrammer/spring-lemon/wiki/Spring-Lemon-Exceptions-Guide) and adds some common features that are useful in other modules, which are discussed below.

## LemonJwsService and LemonJweService classes

Spring Lemon comes with `LemonJwsService` and `LemonJweService`, which are used for creating and parsing JWS and JWE tokens respectively. They use [Nimbus JOSE + JWT](https://connect2id.com/products/nimbus-jose-jwt) under the hood.

## BlueTokenService and GreenTokenService interfaces

LemonJwsService and LemonJweService aren't used directly in Spring Lemon. Instead, `BlueTokenService` and `GreenTokenService`, two interfaces implemented by LemonJwsService and LemonJweService respectively, are used.

Spring Lemon uses BlueTokenService for creating/parsing authorization tokens, and GreenTokenService for creating/parsing other tokens (like forgot-password token). They are defined as beans in `LemonCommonsAutoConfiguration`, as below:

``` java
@Bean
@ConditionalOnMissingBean(BlueTokenService.class)
public BlueTokenService blueTokenService(LemonProperties properties) throws JOSEException {
	
    return new LemonJwsService(properties.getJwt().getSecret());
}

@Bean
@ConditionalOnMissingBean(GreenTokenService.class)
public GreenTokenService greenTokenService(LemonProperties properties) throws KeyLengthException {
	
    return new LemonJweService(properties.getJwt().getSecret());
}
```
Noticed the `@ConditionalOnMissingBean` annotations above? So, if you want to replace the implementations, just define your beans.

## LemonPermissionEvaluator

Do you know that Spring Security provides a [hasPermission](https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#el-common-built-in) expression, which can be used as below:

``` java
@PreAuthorize("hasPermission(#fooParam, 'xyz')")
public void doSomething(Foo fooParam) {
```

The above would ensure that the current user has `xyz` permission for the `fooParam` object – otherwise an AccessDeniedException would be thrown.

But for this to work, you'll need to provide an implementation of the [PermissionEvaluator](https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#el-permission-evaluator) interface.

`LemonPermissionEvaluator` is such an implementation that Spring Lemon comes with, which delegates the task to a `hasPermission` method of the object under check. So, the object under check (Foo in the above case) should have implemented `PermissionEvaluatorEntity`, thus having a hasPermission method.

For more details, look at the source code of `LemonPermissionEvaluator`, as well as `AbstractUser.hasPermission` and `AbstractDocument.hasPermission` methods.

## LemonPrincipal

`LemonPrincipal` is the class that holds the Spring Security principal. To be able to support both form as well as OAuth2/OIDC logins, it implements both `UserDetails` and `OidcUser`.

## UserDto

`UserDto` is meant for holding current user data. It's also used as the return value in some of the Spring Lemon endpoints.

## LemonProperties

All [Spring Lemon related properties](https://github.com/naturalprogrammer/spring-lemon/wiki/Getting-Started-With-Spring-Lemon#setting-up-applicationyml)  are injected into the `LemonProperties` bean.

## AbstractAuditorAware

`AbstractAuditorAware` is a base implementation of Spring Data's [AuditorAware](https://docs.spring.io/spring-data/commons/docs/current/reference/html/#auditing.auditor-aware), which is sub-classed in specific modules.

Notice that it expects an `IdConverter` bean, which as well is provided those specific modules.

## Exception handlers

Spring Lemon Commons comes with a bunch of [exception handlers](https://github.com/naturalprogrammer/spring-lemon/wiki/Spring-Lemon-Exceptions-Guide#exception-handlers), which are coded in the _com.naturalprogrammer.spring.lemon.commons.exceptions.handlers_ package.

## Sending mails

Spring Lemon sends mails by using a bean that implements its `MailSender` interface. It comes with a couple of implementations, viz. `MockMailSender` and `SmtpMailSender`. These are configured in LemonCommonsAutoConfiguration, as below:

``` java
@Bean
@ConditionalOnMissingBean(MailSender.class)
@ConditionalOnProperty(name="spring.mail.host", havingValue="foo", matchIfMissing=true)
public MailSender<?> mockMailSender() {

    return new MockMailSender();
}

@Bean
@ConditionalOnMissingBean(MailSender.class)
@ConditionalOnProperty("spring.mail.host")
public MailSender<?> smtpMailSender(JavaMailSender javaMailSender) {
	
    return new SmtpMailSender(javaMailSender);
}
```

So, providing [SMTP configuration properties](https://github.com/naturalprogrammer/spring-lemon/wiki/Getting-Started-With-Spring-Lemon#optional---sending-emails) in your application will have the SmtpMailSender configured. Otherwise the MockMailSender will be configured, which just writes the mail to the log.

As like most other Spring Lemon beans, providing your own will replace Spring Lemon's.

## Captcha Validation

Spring Lemon supports Google [reCAPTCHA v2](https://developers.google.com/recaptcha/docs/display) validation by providing a `@Captcha` constraint, which can be used in a command object as below:
```
public class SignupForm {
    ...
    @Captcha
    private String captchaResponse;
}
```
To understand how it works, have a look at `CaptchaValidator`, `AbstractUser` and the demo projects.

## Other Validation Constraints

Spring Lemon Commons also comes with a couple of more validation constraints, viz. `@Password` and `@RetypePassword`. To know more, peep inside the `com.naturalprogrammer.spring.lemon.commons.validation` package.

## LecUtils

Last but not the least, do have a look at the `LecUtils` class! It has many handy utility methods.