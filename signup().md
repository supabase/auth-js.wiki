`signUp` lets you create user accounts for your web app. This API will return a promise that gets resolved once the user account has been created.

```js
const { error, user } = await gotrue.signup({
  email: 'example@email.com',
  password: 'example-password'
})
```

## Parameters

* **email** [string | Len: 1-100] - The username for the account to be login.
* **password** [string | Len: 6-1000] - The password for the account to be login.
* **providerToken** [string | optional] - If using OAuth, you can instead sign a user up with the provided OAuth token

## Results

## Notes

## Errors

* ParamsMustBeObject
* UsernameMissing
* UsernameOrPasswordMismatch
* UsernameCannotBeBlank
* UsernameTooLong
* UsernameMustBeString
* PasswordMissing
* PasswordCannotBeBlank
* PasswordTooShort
* PasswordTooLong
* PasswordMustBeString
* PasswordAttemptLimitExceeded
* RememberMeValueNotValid
* SessionLengthMustBeNumber
* SessionLengthTooShort
* SessionLengthTooLong
* KeyNotFound
* AppIdNotSet
* AppIdNotValid
* UserAlreadySignedIn
* ServiceUnavailable