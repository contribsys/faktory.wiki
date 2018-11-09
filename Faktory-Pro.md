## Purchase

TBA

## Installation

Please note that Faktory and Faktory Pro are still very young.  If you have any problems, please [open an issue](https://github.com/contribsys/faktory/issues/new) so I can help and improve things!

### OSX

Each [Faktory release](https://github.com/contribsys/faktory/releases) has a corresponding Faktory Pro OSX binary available.  You can replace the Homebrew OSS `faktory` binary with Faktory Pro's `faktory` in order to test drive the commercial functionality.  Note that the production environment (`-e production`) requires a valid license so you can only use it in development mode.

```
tar xjf faktory-pro*.osx.tbz
cp ./faktory /usr/local/bin
/usr/local/bin/faktory --help
```

### Linux

Faktory Pro is distributed as a Debian package, appropriate for use in any modern Debian flavor, with Ubuntu 16.04 and 18.04 officially supported.  Upon purchase, you will be emailed a username/password combination.  You will use this to access the Faktory Pro download site.  Since the site uses TLS, you will need to ensure your Linux machines can download packages via https:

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
cat ... > /etc/faktory/license
```

It will replace any `faktory` package you already have installed.

## Docker

Faktory provides an OSS Docker image for all to use.  Faktory Pro is an enhanced Faktory binary so you can build your own Faktory Pro Docker image by replacing the binary:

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
COPY ./license /etc/faktory/license

EXPOSE 7419 7420
CMD ["/faktory", "-w", ":7420", "-b", ":7419", "-e", "development"]
```

(Adjust those CMD arguments as you wish.)  Tag the new image and push it to a private repo for your own internal use.

## Licensing

Faktory Pro is commercial -- you purchase it to get extra features and that money ensures Faktory remains supported for the foreseeable future.  The pricing is per-production server.  Faktory has the notion of environment -- you start Faktory in development or production and only pay for production servers.  The default environment is development, you must enable production.

With Faktory Pro development servers, I envision a team of developers, all starting a Faktory Pro server on their own laptops to develop their applications.  In development mode, Faktory Pro does not require any license key so you don't need to worry about distributing private keys/licenses/credentials to your engineering team.  However development mode comes with notable restrictions to prevent people from abusing this trust.  When Faktory Pro is started with `-e development` (the default):

* The Redis Gateway feature is disabled -- it doesn't make sense to enable real-time replication for a local development server
* Cron stops after approximately 30 minutes.

With a Faktory Pro production server, you start Faktory Pro with `-e production`.

* The server will exit unless FAKTORY_LICENSE is set or /etc/faktory/license is valid.
* If the server cannot contact the license server after one hour or the license is expired, the Pro features may stop working.

All of these points are logged on startup.  Suggestions to improve these policies are always welcome; I want to achieve a fair balance between ease of use and ensuring active users continue their subscriptions.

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
