Sublevels layout:

 - `main`
   - `township-access`: Stores the users' access scopes (rights)
   - `township-auth`: Stores the authentication credentials. User/pass, etc.
   - `township-auth-indexes`: indexes for `township-auth`. For basic auth, provides email->cred lookup
   - `township-token`: Stores invalidated tokens.