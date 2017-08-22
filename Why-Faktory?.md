Faktory is a background job system, allowing applications to scale their data processing across many systems.  There are many other systems that do this, how does Faktory compare?

Faktory has several advantages:

* It's language agnostic - you can run worker processes in any language you want.  If your business goes polyglot, Faktory can too.
* It's designed for background jobs - you get error handling, the retry process and a very useful Web UI all built in.
* It's all built in - one server binary does it all: data storage, web UI, etc.  No other dependencies; just run a worker process to execute jobs.

### Language Specific

* Sidekiq - Ruby-specific, requires redis, from the developers of Faktory
* Celery - Python-specific, requires a data store
* Hangfire - .NET-specific, requires a data store

### Language Agnostic

* beanstalkd (not maintained)
* kestrel (from Twitter, not maintained)

### Other

Other systems aren't designed for background jobs but can but used to implement them, at the risk of being more complicated.

* rabbitmq
* nsq
* kafka

### Support

Like other open source job systems, Faktory's core is open source.  The price of free is burned out maintainers.  Faktory will have a Pro version for sale which will have additional features and ensure maintenance and support for years to come.