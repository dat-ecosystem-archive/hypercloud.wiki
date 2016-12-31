## Layout

 - `main`
   - `township-access`: Stores the users' access scopes (rights)
   - `township-auth`: Map of `key => Auth object`.
   - `township-auth-indexes`: Map of `email => Auth object`.
   - `township-token`: Stores invalidated tokens.
   - `settings`: Map of `key => Settings object`.
     - `indexes`: Index of `username => key`, `profileUrl => key`.

## Auth object

Schema:

```
{
  key: String, uuid
  basic: {
    email: String
    hash: String, hashed password
    salt: String, salt used on hashed password
  }
}
```

## Settings object

Schema:

```
{
  username: String, the chosen username
  profileUrl: String, the url of the profile dat
  createdAt: Number, the timestamp of creation time
  
  isEmailVerified: Boolean
  emailVerifyToken: String, the random verification token

  isProfileDatVerified: Boolean
}
```