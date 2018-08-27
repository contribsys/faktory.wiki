## How fast is Faktory?

A simple setup with one Go worker process running 20 threads on my laptop can produce and consume over 5000 jobs/sec steadily.  I've done no profiling and optimization yet so I suspect that can be improved.  Help welcome.

## How does Faktory compare to other background job systems?

Faktory has several advantages:

* It's language agnostic - you can run worker processes in any language you want.  If your business goes polyglot, Faktory can too.
* It's designed for real-world business apps - you write the jobs, it gives you error handling, the retry process and a very useful Web UI.
* It's all built in - one server binary manages it all: data storage, web UI, etc.  No other dependencies; just run a worker process to execute jobs.