Faktory tries to be as simple to manage as possible.  The most important element to understand is that Faktory has a notion of "environment", which is `development` by default.  If you deploy Faktory, you should change this to `production`.

## In Production

Faktory stores its data in `/var/lib/faktory/db`.

Faktory starts a local copy of Redis for storage, it must be installed and in the PATH prior to starting Faktory. The Faktory Docker image ships with its own Redis binary.

## In Development

Faktory stores its data in `~/.faktory/db`.  On macOS, `brew install faktory` will also install Redis.

# Managing Redis

Faktory starts its own private copy of Redis to minimize ops hassle.

## Backups

You can backup your Faktory data with a simple `cp`.  This command in crontab will keep 60 backups, rotating one per minute:

```
* * * * * root cp /var/lib/faktory/db/faktory.rdb /backups/faktory.\`date +%M\`.rdb
```

## Replication

If you want real-time replication rather than minutely backups, you can use Faktory Pro's [Redis Gateway](https://github.com/contribsys/faktory/wiki/Pro-Redis-Gateway).

## CLI access

Faktory talks to Redis over a local Unix socket at `/var/lib/faktory/db/redis.sock`.  While Faktory is running, you can attach redis-cli.  Keep it read-only unless you like to live dangerously and risk crashing Faktory:

```
$ redis-cli -s /var/lib/faktory/db/redis.sock
> info
```