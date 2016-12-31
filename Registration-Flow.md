## Step 1. Register (POST /v1/register)

User POSTS to `/v1/register` with body:

```
{
  email: String
  username: String
  password: String
}
```

Server creates a new account for the user. A random 32-byte email-verification nonce is created. The user record indicates:

profileUrl|scopes|isEmailVerified|isProfileVerified|emailVerifyNonce|profileVerifyToken
----------|------|---------------|-----------------|----------------|------------------
null|none|false|false|XXX|null

Server sends an email to the user with the `emailVerifyNonce`. 

Server responds 200 with HTML/JSON indicating to check email.

## Step 2. Verify (POST /v1/verify)

User POSTS `/v1/verify` with body:

```
{
  email: String, email used to register
  nonce: String, verification nonce
}
```

Server updates user record to indicate:

profileUrl|scopes|isEmailVerified|isProfileVerified|emailVerifyNonce|profileVerifyToken
----------|------|---------------|-----------------|----------------|------------------
null|user|true|false|null|null

Sever generates session JWT and responds 200 with auth=token.

## Step 3. Profile (POST /v1/account)

User creates/selects a profile dat.

User POSTS `/v1/account` with JWT and body:

```
{
  profileUrl: String, the URL of the profile dat
}
```

Server generates the `profileVerifyToken` (a non-expiring signed JWT) with the following content:

```
{
  email: String, email used to register
  username: String, username used to register
  profileUrl: String, the URL of the profile dat
}
```

Server updates user record to indicate:

profileUrl|scopes|isEmailVerified|isProfileVerified|emailVerifyNonce|profileVerifyToken
----------|------|---------------|-----------------|----------------|------------------
XXX|user|true|false|null|XXX

Server adds the profile dat to its swarm.

Server responds 200 with the body:

```
{
  profileVerifyToken: String, the encoded token
  hostname: String, the hostname of this service
}
```

User writes the `profileVerifyToken` to the `/proofs/:hostname` file of their profile dat.

User GETS `/v1/account` periodically to watch for successful sync (indicated by `isProfileVerified==true`).

Server receives proof-file in the profile dat and updates user record to indicate:

profileUrl|scopes|isEmailVerified|isProfileVerified|emailVerifyNonce|profileVerifyToken
----------|------|---------------|-----------------|----------------|------------------
XXX|user|true|true|null|null