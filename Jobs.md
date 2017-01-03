Jobs are behaviors that either get triggered by a message, or auto-scheduled by a timer. The manager provides an interface for adding, removing, starting, and completing jobs. It is up to executors to watch the jobs queue, start jobs, and then complete them.

## Manager API

The manager is a souped-up event broker. When it comes time to scale horizontally, it will be internally rewritten to use RabbitMQ.

```js
jobs.queue(name[, data])          // add a one-time job
jobs.schedule(name, when[, data]) // schedule a recurring job (cron syntax)
jobs.addHandler(name, job => ...) // add a handler for the job
jobs.removeHandler(handlerId)     // remove a handler
jobs.markDone(job)                // remove the job from the queue
```

Example of setting up jobs:

```js
// onetime job:
jobs.queue('verify-profile-dat', { userId: '...', url: '...' })

// recurring job: (should be run during app startup)
jobs.schedule('clean-unverified-users', '0 0 0 * * *')  // run at midnight every day
jobs.schedule('clean-unverified-users', '0 0 12 * * *') // also run at noon every day
```

Example of handling jobs:

```js
var { hostname } = config
jobs.addHandler('verify-profile-dat', job => {
  var { userId, url } = job.data
  readDatFile(`${url}/proofs/${hostname}`, (err, data) => {
    // ...
    jobs.markDone(job)
  })
})
```

## Jobs

### Verify Profile Dat

 - Name: `verify-profile-dat'
 - Runs: on request
 - Task: Read the proof file in the profile, verify the proof, and update the user record.
 - Data:
   - `userId`: ID of the account that is attached to the profile
   - `url`: URL of the profile-dat
 - Preconditions:
   - User account should have its email verified
   - Profile-dat and the proof-file should be locally available

### Unverified User Cleanup

 - Name: `clean-unverified-users`
 - Runs: daily
 - Task: Deletes any user records older than a day with `isEmailVerified==false`