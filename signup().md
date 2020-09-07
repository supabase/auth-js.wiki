`signUp` lets you create user accounts for your web app. This API will return a promise that gets resolved once the user account has been created.

```js
const { error, user } = await gotrue.signup({
  username: 'example-username',
  password: 'example-password'
})
```