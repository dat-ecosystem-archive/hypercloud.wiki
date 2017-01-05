## Layout

 - `main`
   - `archives`: Map of `key => Archive object`.
   - `dead-archives`: Map of `key => undefined`. A listing of archives with no hosting users, and which need to be deleted.

## Archive object

Schema:

```
{
  key: String, the archive key

  hostingUsers: Array(String), list of user-ids hosting the archive

  updatedAt: Number, the timestamp of the last update
  createdAt: Number, the timestamp of creation time
}
```