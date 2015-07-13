When a client application will start, it will first need to know certain properties and data from the server side. For example, the _ReCaptcha site key_ would be needed if you are using _ReCaptcha_. The currently logged in user information also will be needed.

To fetch this information, do

```console
GET /api/core/context
```

The response will look as below
``` json
{
    "loggedIn": null,
    "context": {
        "reCaptchaSiteKey": "Your Re captcha site key",
        "shared": {
            "fooBar": "The value you have put under lemon.shared.fooBar in application properties"
        }
    }
}
```
assuming no one has loggedin. If someone has logged in, `loggedIn` will look as below:
