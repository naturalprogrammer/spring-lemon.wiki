`POST /login` with `username` and `password` parameters should log a user in. The response should look like this:

{
    "id": 1,
    "createdDate": null,
    "lastModifiedDate": null,
    "version": 0,
    "email": "admin@example.com",
    "password": null,
    "verificationCode": null,
    "forgotPasswordCode": null,
    "roles": [
        "ADMIN"
    ],
    "captchaResponse": null,
    "unverified": false,
    "blocked": false,
    "admin": true,
    "editable": true,
    "rolesEditable": false,
    "name": "Administrator",
    "enabled": true,
    "authorities": [
        {
            "authority": "ROLE_ADMIN"
        }
    ],
    "username": "admin@example.com",
    "accountNonLocked": true,
    "credentialsNonExpired": true,
    "accountNonExpired": true,
    "new": false
}
