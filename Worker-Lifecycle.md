Faktory is a background job server.  Faktory workers are necessary to execute those jobs.

## Lifecycle

A Faktory worker process uses one or more threads to execute jobs.  The four steps are:

* Connect
* Fetch
* Execute
* Report Result

## Connect

The worker process opens a TCP connection to Faktory.  This connection is designed to be long-lasting.  Every connection opened to Faktory must first provide an AHOY command with JSON data about the process:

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

The return value will be empty or the JSON for the job payload.

Notes: the list of queues will be checked in the order given.  If all queues are empty, **fetch will block for 2 seconds, waiting for a job from the first queue**.  This short blocking period serves several purposes:

* Clients don't slam Faktory with thousands of queue checks per second.
* Jobs are dispatched to a waiting worker within microseconds of being enqueued.
* Since the blocking is relatively short, we don't need to worry about TCP keepalives.

## Execute

The FETCH reserves the job for the worker for 30 minutes.  The worker **must** send an ACK or FAIL for the Job's JID by that time or the job will be released for re-execution.  You can adjust this timeout by setting the job's `reserve_for` element:

```ruby
# ruby
faktory_options reserve_for: 1.hour
# raw JSON
"reserve_for": 3600,
```

## Report Result

The result of a job execution is either success, ACK, or failure, FAIL.

```
ACK {"jid":"8712638abd2"}
```

```
FAIL {"jid":"8712638abd2", "errtype":"RuntimeError", "message":"Invalid argument", "backtrace":["line1","line2"]}
```

FAIL should include error data about the failure if possible for display in the Web UI.  Keep in mind that backtraces can be quite large in many cases; they can be limited to the top 20 lines only with the `backtrace` option in the job payload.  Out of the box, Faktory limits error messages to 1000 bytes and backtraces to the first 30 lines.

```ruby
# ruby
faktory_options backtrace: 20
# raw JSON
"backtrace":20
```

# Best Practices

## URL Configuration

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
