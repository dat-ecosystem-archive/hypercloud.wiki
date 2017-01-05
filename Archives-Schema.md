## Layout

 - `main`
   - `archives`: Map of `key => Archive object`.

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