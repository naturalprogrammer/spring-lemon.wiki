A user signup can be done by posting JSON data like this:

```
POST /core/api/signup
{
   email: "newuser@example.com"
   name: "New User",
   password: "a_password",
   captchaResponse: "03AHJ_Vutsw6GfHd5aJLz1b7-v9K6hE40Uvt6 ..."
}
```

### Fields
1. Email not blank, should be less than 250 characters, should be unique
1. Password not blank, should be between 6 and 30 characters
1. Name: A custom field added by the application
1. captchaResponse: ReCaptcha response

### Processing
1. Creates an unverified user
1. Sends a verification mail
1. Logs the user in

### Returns
1. Logged in user data, like this:
```
)]}',
{
   id: 8,
   email: "newuser@example.com",
   roles: ["UNVERIFIED"],
   unverified: true,
   blocked: false,
   admin: false,
   editable: true,
   rolesEditable: false,
   name: "New User"
}
```
