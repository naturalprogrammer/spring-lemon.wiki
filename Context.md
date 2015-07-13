# Getting the context data

Call `GET /api/core/context` at startup (or anytime) to fetch
* the useful application properties like the _ReCaptcha site key_, and
* data about the currently logged in user

### Example responses
##### When no one is logged in
``` javascript
{
    loggedIn: null,
    context: {
        reCaptchaSiteKey: "Your Re captcha site key",
        shared: {
            fooBar: "The value of lemon.shared.fooBar in application properties"
            /* ... other lemon.shared.* properties ... */
        }
    }
}
```
##### When someone is logged in
```javascript
{
    loggedIn: {
        id: 1,
        email: "admin@example.com",
        roles: [
            "ADMIN"
        ],
        unverified: false,
        blocked: false,
        admin: true,
        editable: true,
        rolesEditable: false,
        name: "Administrator",
        enabled: true,
        username: "admin@example.com",
        accountNonExpired: true,
        accountNonLocked: true,
        credentialsNonExpired: true
    },
    context: {
        reCaptchaSiteKey: "ReCaptcha site key",
        shared: {
            fooBar: "The value of lemon.shared.fooBar in application properties"
            /* ... other lemon.shared.* properties ... */
        }
    }
}
```

### How to include more properties
To include a property, say `myCustom`, in the response, either

1. have it as `lemon.shared.myCustom` in application properties, or
2. override the `getContext` method of `LemonService`

### How to include more user fields
Override the `userForClient` method of `LemonService`