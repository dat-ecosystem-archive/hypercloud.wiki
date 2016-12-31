Pages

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

### GET /v1/account

Responds with the authenticated user's [settings object](https://github.com/joehand/hypercloud/wiki/Users-Schema#settings-object).

### POST /v1/account

Updates the authenticated user's [settings object](https://github.com/joehand/hypercloud/wiki/Users-Schema#settings-object)

Body: (all fields optional)

```
{
  username: String, the chosen username,
  profileUrl: String, the url of the profile dat
}
```