`signUp` lets you create user accounts for your web app. This API will return a promise that gets resolved once the user account has been created.

```
userbase.signUp({
  username: 'example-username',
  password: 'example-password'
}).then((user) => {
  // user account created
}).catch((e) => console.error(e))
```