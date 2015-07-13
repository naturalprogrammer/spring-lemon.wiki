`POST /login` with `username` and `password` parameters should log a user in. The response should look like this:
``` javascript
{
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
}
```
The response will also have a `JSESSIONID` cookie, which must be sent in all subsequent calls. (Browsers do it automatically.)

Trying to post wrong credentials will result in a _401 Unauthorized_ response with body like this:
``` json
{
    "status":401,
    "error":"Unauthorized",
    "message":"Authentication Failed: Bad credentials"
}
```
### Remember Me
Adding `rememberMe=true` parameter to the login request will return a cookie named `rememberMe` in the response. Using that cookie in a subsequent request, which browsers automatically do, will log the user in, irrespective of whether his earlier session is active.
If the user does not log in within two weeks, _remember me_ expires. To change this time span, or the name of the parameter or cookie, you can override `LemonSpringSecurity.rememberMeServices` method. 