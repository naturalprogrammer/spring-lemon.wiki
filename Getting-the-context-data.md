Call `GET /api/core/context` at startup (or anytime) to fetch
* the useful application properties like the _ReCaptcha site key_, and
* data about the currently logged in user

Its response will look as below
``` javascript
{
    loggedIn: null,
    context: {
        reCaptchaSiteKey: "Your Re captcha site key",
        shared: {
            fooBar: "The value you have put under lemon.shared.fooBar in application properties"
            /* ... other lemon.shared.* properties ... */
        }
    }
}
```
assuming no one has loggedin. If someone has logged in, it will look as below:
