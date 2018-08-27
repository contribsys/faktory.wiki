Faktory tries to be as simple to manage as possible.  The most important element to understand is that Faktory has a notion of "environment", which is `development` by default.  If you deploy Faktory, you should change this to `production`.

## In Production

Faktory stores its data in `/var/lib/faktory/db`.

Faktory starts a local copy of Redis for storage, it must be installed and in the PATH prior to starting Faktory. The Faktory Docker image ships with its own Redis binary.

## In Development

You must have Redis installed.  On macOS, use `brew install redis`.

Faktory stores its data in `~/.faktory/db`.