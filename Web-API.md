Main APIs

```
GET / - front page
GET /:username - get a user's profile
GET /:username/:datname - get info about a user's dat
```

User APIs

```
POST /v1/register
POST /v1/login
POST /v1/logout
GET  /v1/account - get my info & settings
POST /v1/account - update my settings
```

Admin APIs

```
POST /v1/admin/dats/add - add a dat to hypercloud
POST /v1/admin/dats/remove - remove a dat from hypercloud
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
  username: String, from user's settings object
  profileUrl: String, the url of the profile-dat
  profile: Object, the profile.json of the user
}
```

Response (html): TODO

Response (json) when `?view=dats`:

```
{
  dats: Object, list of the user's dats (name =>url)
}
```

Response (html) when `?view=dats`: TODO

### GET /:username/:datname

Lookup archive info.

Response (json):

```
{
  user: String, the owning user's name
  dat: String, the name of the dat
  url: String, the url of the dat
}
```

Response (html): TODO

## User APIs

### GET /v1/account

Responds with the authenticated user's [settings object](https://github.com/joehand/hypercloud/wiki/Users-Schema#settings-object).

Response (json):

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileUrl: String, the url of the profile dat
}
```

### POST /v1/account

Updates the authenticated user's [settings object](https://github.com/joehand/hypercloud/wiki/Users-Schema#settings-object)

Body (json):

All fields are optional. If a field is omitted, no change is made.

```
{
  username: String, the chosen username,
  profileUrl: String, the url of the profile dat
}
```

## Admin APIs

### GET /v1/admin/users

Run queries against the users DB.

Query params:

 - `?sort=`. Values: `createdBy` `email`

Response (json):

```
{
  users: [{
    email: String, the user's email address
    username: String, the chosen username
    profileUrl: String, the url of the profile dat
    isEmailVerified: Boolean
    isProfileDatVerified: Boolean
    scopes: Array of strings, what is this user's perms?
  }, ...]
}
```

Scope: `admin:users`

### GET /v1/admin/users/:id

Response (json):

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileUrl: String, the url of the profile dat
  profile: Object, the profile.json of the user
  isEmailVerified: Boolean
  isProfileDatVerified: Boolean
  scopes: Array of strings, what is this user's perms?
}
```

Scope: `admin:users`

### POST /v1/admin/users/:id

Body (json):

All fields are optional. If a field is omitted, no change is made.

```
{
  email: String, the user's email address
  username: String, the chosen username
  profileUrl: String, the url of the profile dat
  scopes: Array of strings, what is this user's perms?
}
```

Scope: `admin:users`

### POST /v1/admin/users/:id/suspend

Scope: `admin:users`

### POST /v1/admin/users/:id/unsuspend

Scope: `admin:users`