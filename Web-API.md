Main APIs

```
GET / - front page
GET /:username - get a user's profile
GET /:username/:datname - get info about a user's dat
```

Archive APIs

```
GET /:archiveKey
POST /v1/dats/add
POST /v1/dats/remove
```

User APIs

```
POST /v1/register
POST /v1/verify
POST /v1/login
POST /v1/logout
GET  /v1/account - get my info & settings
POST /v1/account - update my settings
```

Admin APIs

```
GET  /v1/admin/users - query users
GET  /v1/admin/users/:id - get user info & settings
POST /v1/admin/users/:id - update user settings
POST /v1/admin/users/:id/suspend - suspend a user account
POST /v1/admin/users/:id/unsuspend - unsuspend a user account
```

## Main APIs

### GET /

Home page.

Response (html): TODO

### GET /:username

Lookup user profile.

Response (json):

```
{
  username: String, from user's account object
  profileURL: String, the url of the profile-dat
  profile: Object, the profile.json of the user
}
```

Response (html): TODO

Response (json) when `?view=dats`:

```
{
  dats: [{
    url: String, dat url
    name: String, optional shortname assigned by the user
    title: String, optional title extracted from the dat's manifest file
    description: String, optional description extracted from the dat's manifest file
  }]
}
```

Response (html) when `?view=dats`: TODO

### GET /:username/:datname

Lookup archive info. `datname` can be the user-specified shortname, or the dat key.

Response (json):

```
{
  user: String, the owning user's name
  url: String, the url of the dat
  name: String, optional shortname assigned by the user
  title: String, optional title extracted from the dat's manifest file
  description: String, optional description extracted from the dat's manifest file
}
```

Response (html): TODO

## Archive APIs

### GET /:archiveKey

Response (json) when `?view=status`:

```
{
  progress: Number, a percentage (from 0 to 1) of upload progress
}
```

### POST /v1/dats/add

Request body (json). Can supply `key` or `url`:

```
{
  key: String
  url: String
  name: String, optional shortname for the dat
}
```

Adds the user to the archive's `hostingUsers`.

### POST /v1/dats/remove

Request body (json). Can supply `key` or `url`:

```
{
  key: String
  url: String
}
```

Removes the user from the archive's `hostingUsers`.

## User APIs

### POST /v1/login

Request body (json). All fields required:

```
{
  email: String
  password: String
}
```

Generates a session JWT and provides it in response headers.

### POST /v1/register

[Step 1 of the register flow](https://github.com/joehand/hypercloud/wiki/Registration-Flow#step-1-register-post-v1register)

Request body (json). All fields required:

```
{
  email: String
  username: String
  password: String
}
```

### POST /v1/verify

[Step 2 of the register flow](https://github.com/joehand/hypercloud/wiki/Registration-Flow#step-2-verify-post-v1verify)

Request body (json). All fields required:

```
{
  username: String, username of the account
  nonce: String, verification nonce
}
```

Like `/v1/login`, generates a session JWT and provides it in response headers.

### GET /v1/account

Responds with the authenticated user's [account object](https://github.com/joehand/hypercloud/wiki/Users-Schema#account-object).

Response body (json):

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileURL: String, the url of the profile dat
  profileVerifyToken: String, the profile verification token
}
```

### POST /v1/account

[Step 3 of the registration flow.](https://github.com/joehand/hypercloud/wiki/Registration-Flow#step-3-profile-post-v1account)

Updates the authenticated user's [account object](https://github.com/joehand/hypercloud/wiki/Users-Schema#account-object)

Request body (json):

All fields are optional. If a field is omitted, no change is made.

```
{
  username: String, the chosen username,
  profileURL: String, the url of the profile dat
}
```

Response body (json) if a new `profileURL` is specified:

```
{
  profileVerifyToken: String, the encoded token
  hostname: String, the hostname of this service
}
```

## Admin APIs

### GET /v1/admin/users

Run queries against the users DB.

Query params:

 - `?sort=`. Values: `createdBy` `email`

Response body (json):

```
{
  users: [{
    email: String, the user's email address
    username: String, the chosen username
    profileURL: String, the url of the profile dat
    isEmailVerified: Boolean
    isProfileDatVerified: Boolean
    scopes: Array of strings, what is this user's perms?
  }, ...]
}
```

Scope: `admin:users`

### GET /v1/admin/users/:id

Response body (json):

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileURL: String, the url of the profile dat
  profile: Object, the profile.json of the user
  isEmailVerified: Boolean
  isProfileDatVerified: Boolean
  emailVerifyNonce: String, the random verification nonce
  profileVerifyToken: String, the profile verification token
  scopes: Array of strings, what is this user's perms?
}
```

Scope: `admin:users`

### POST /v1/admin/users/:id

Request body (json):

All fields are optional. If a field is omitted, no change is made.

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileURL: String, the url of the profile dat
  scopes: Array of strings, what is this user's perms?
}
```

Scope: `admin:users`

### POST /v1/admin/users/:id/suspend

Scope: `admin:users`

### POST /v1/admin/users/:id/unsuspend

Scope: `admin:users`