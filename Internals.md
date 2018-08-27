Faktory uses Redis under the covers for its storage engine.  In practice, Faktory's high-level data design is very similar to [Sidekiq](http://sidekiq.org).

## Data Design

Faktory uses a single Redis database to hold all data; the data can be found in various sorted sets and lists.

* working - current set of jobs in-progress, the Busy tab
* retries - jobs which have failed and are scheduled to retry in the future, the Retries tab
* dead - jobs which have failed too often, the Dead tab
* scheduled - jobs to be executed in the future, the Scheduled tab
* "queue:default" - list for queue "default"

Worker heartbeat data is ephemeral since it is refreshed constantly.

## Debugging

If you have Faktory locally for development, you can use `make run` to start Faktory and `make mon` to monitor the associated Redis instance and its low-level Redis operations in real time.