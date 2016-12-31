## Layout

 - `main`
   - `township-access`: Stores the users' access scopes (rights)
   - `township-auth`: Stores the authentication credentials. User/pass, etc.
   - `township-auth-indexes`: indexes for `township-auth`. For basic auth, provides email->cred lookup
   - `township-token`: Stores invalidated tokens.
   - `settings`: Map of email => settings obj.
     - `byusername`: Index of username => email.

## Settings object

Schema:

```
{
  username: String, the chosen username,
  dat: String, the url of the profile dat
}
```