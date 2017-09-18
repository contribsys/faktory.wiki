Faktory is a background job server.  Faktory workers are necessary to execute those jobs.

## Definition

A Faktory worker process uses one or more threads to connect, reserve and execute Faktory jobs.

## Connection

Every connection opened to Faktory must first provide an AHOY command with JSON data about the process:

```
AHOY {
 "hostname":"MikeBookPro.local",
 "wid":"4qpc2443vpvai",
 "pid":2676,
 "labels":["golang"],
 "salt":"14e14f43bdf6b383",
 "pwdhash":"1e440e3f3d2db545e9129bb4b63121b6b09d594dae4344d1d2a309af0e2acac1"
}
```

Definition:

* wid - worker id, a unique random string for every worker process
* hostname/pid - specifics about the machine and process for this worker
* labels - application-specific labels, shown in the Web UI
* salt/pwdhash - used to authenticate each connection

Hostname and PID are informational, for debugging use in the Web UI, but not useful in all environments (e.g. Heroku, containers).

## Authentication

`salt` is a nonce string that should change for every connection opening.  The Go client uses the hex form of `time.Now().UnixNanos()`.  A Ruby client might use `Time.now.to_f.to_s`.  A UUID or random 64-bit integer are also good candidates.

`pwdhash` is hex(sha256(password + salt)).

## Fetching Jobs

A worker can request a job from a list of queues with the `fetch` command:

```
FETCH critical default low
```

The list of queues will be checked in the order given.  If the queues are empty, fetch will **block** for 2 seconds, waiting for a job from the first queue.

The return value will be empty or the JSON for the job payload.

## Execution

The FETCH reserves the job for the worker for 30 minutes.  The worker **must** send an ACK or FAIL for the Job's JID by that time or the job will be released for re-execution.  You can adjust this timeout by setting the job's `reserve_for` element:

```ruby
# ruby
faktory_options reserve_for: 1.hour
# raw JSON
"reserve_for": 3600,
```

## Result

The result of a job execution is either success, ACK, or failure, FAIL.

```
ACK 8712638abd2
```

ACK only accepts the JID for a job.

```
FAIL {"jid":"8712638abd2", "errtype":"RuntimeError", "message":"Invalid argument", "backtrace":["line1","line2"]}
```

FAIL takes a JSON hash of the Job ID plus optional error data about the failure.

## Best Practices

### Configuration

Worker processes should allow configuration of the Faktory server URL via environment variable.  It's normal for modern apps to run on Heroku or other managed environments where memcached, redis, postgresql and other daemons are provided as managed add-ons.  In this case, the URL is provided to the application via URL passed as an ENV variable specific to the service:

```
REDISTOGO_URL=redis://...
```

Best practice is for the application developer to provide *_PROVIDER, which tells the client which ENV variable contains the server URL.

```
REDIS_PROVIDER=REDISTOGO_URL
```

We recommend the same pattern for Faktory:

```
FAKTORYTOGO_URL=tcp://:password@hostname:7419
FAKTORY_PROVIDER=FAKTORYTOGO_URL
```
