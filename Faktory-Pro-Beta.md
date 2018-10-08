Faktory 0.9 completely overhauls Faktory's storage to use Redis instead of RocksDB.  To make this change more gradual, I'm releasing several betas for people to test.

## How it Works

Faktory starts a private copy of Redis as a child process.  This Redis does not listen on TCP but uses a named socket for security, reliability and speed.

* If Redis crashes, Faktory will crash also.  This is a Good Thing™ as Faktory can't get out of sync with Redis or "half-perform" an operation for a worker. Systemd will restart the process. With Docker, use `docker run --restart always` to restart a crashed container.  In practice, I've never seen a Redis stable release crash.
* Faktory's storage directory (default: `/var/lib/faktory/db`) will hold three things: faktory.rdb (the actual data), redis.log (Redis's logfile) and redis.sock (the named socket to connect to Redis).

## How to Run

### Docker:

```
docker run --restart always --rm -it 
  -v faktory-data:/var/lib/faktory 
  -p 127.0.0.1:7419:7419 -p 127.0.0.1:7420:7420 
  contribsys/faktory:0.9.0-beta2
  /faktory -b 0.0.0.0:7419 -w 0.0.0.0:7420 -e production
```

You need to provide a Docker volume named faktory-data, which will hold Faktory's persistent data across container restarts.

### DEB/RPM:

Binaries are not available yet but you can make your own systemd-native DEB/RPM if you have a local Go development toolchain with `make prepare; make test; make clean build package`.  You will need to ensure your server system has Redis installed locally and in Faktory's PATH (it does not need to be running).

Binary package distribution is still a hard problem for OSS projects, suggestions welcome.

## Features

### Cron

Faktory Pro can enqueue jobs periodically by adding a TOML file to `/etc/faktory/conf.d` with your set of cron jobs:

```toml
[[cron]]
  schedule = "*/5 * * * *"
  [cron.job]
    type = "FiveJob"
    queue = "critical"
    [cron.job.custom]
      foo = "bar"

[[cron]]
  schedule = "12 * * * *"
  [cron.job]
    type = "HourlyReport"
    retry = 3

[[cron]]
  schedule = "* * * * *"
  [cron.job]
    type = "EveryMinute"
```

Note the ability to configure the queue, retries and custom job elements.  You may have as many TOML files in /etc/faktory/conf.d as you wish, all `[[cron]]` elements will be merged together.

Faktory Pro will reload cron jobs (really all configuration) without shutting down if you send the HUP signal:

```
# systemd service
ExecReload=/bin/kill -HUP $MAINPID
> systemctl reload faktory

# docker container
> docker kill --signal=HUP <container>
```

## Redis Gateway

Faktory uses a local copy of Redis to maintain and persist job data but does not expose it via TCP for security and support reasons.  Faktory Pro can configure Redis to listen on a port, allowing replicas, remote access and other operational activities.  To do this, you set `FAKTORY_REDIS_PORT=16379` (or whichever port you want).

> **WARNING**: Faktory's Redis must not be shared with any other application or infrastructure. It should be treated as read only if Faktory is running.

The gateway port is not reconfigurable at runtime.  If you want to enable or disable it, you must restart Faktory.

## Expiring Jobs

Faktory can automatically expire jobs which have passed a preset time.  Expiring jobs are very useful for actions which aren't useful after some time: things like cache invalidation, creating time-sensitive reports, etc.

You provide an expiration time in the job's custom data:

```ruby
require 'time'
one_hour_from_now = (Time.now + 3600).utc

job = {
  'jobtype' => 'SomeJob', 
  'args' => [1,2,3],
  'custom' => { 'expires_at' => one_hour_from_now.iso8601 } # "2018-10-10T21:19:35Z"
}
client = Faktory::Client.new
client.push(job)
```

Faktory will log a message when it expires a job; this is so jobs don't just "disappear" and there is a record of their expiration.

> D 2018-10-08T21:24:05.846Z JID 3374020d83e39c34: Halt: job expired

