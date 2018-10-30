## Purchase

TBA

## Installation

Upon purchase, you will be emailed a username/password combination.  You will use this to access the Faktory Pro download site.  Since the site uses TLS, you will need to ensure your Linux machines can download packages via https:

```
sudo apt-get install -y apt-transport-https
```

Next, add `/etc/apt/sources.list.d/faktory.list`:

```
deb https://dl.contribsys.com/fpro/apt stable main
```

Then, add your credentials to `/etc/apt/auth.conf`:

```
machine dl.contribsys.com login $USERNAME password $PASSWORD
```

Now add our public key, update and install `faktory-pro`:

```
curl https://dl.contribsys.com/public.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y faktory-pro
```

It will replace any `faktory` package you already have installed.

## Docker

Faktory provides an OSS Docker image for all to use.  Faktory Pro is an enhanced Faktory binary so we'll build our own Faktory Pro Docker image by replacing the binary:

### Step 1

Extract the Faktory Pro binary from the .deb:

```sh
apt download faktory-pro
ar -x faktory-pro*.deb
tar -xjf data.tar.bz2 ./usr/bin/faktory
```

### Step 2

Build the modified Docker image by creating this Dockerfile and running `docker build .`:

```docker
# Dockerfile
FROM contribsys/faktory:latest
COPY ./usr/bin/faktory /

EXPOSE 7419 7420
CMD ["/faktory", "-w", ":7420", "-b", ":7419", "-e", "development"]
```

You may tag that image and push it to a private repo for your own internal use.

## Features

### Package Repository

Faktory OSS releases are distributed as package files which must be downloaded and installed manually.  Faktory Pro is distributed via a standard DEB/RPM repository for easy upgrades.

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
