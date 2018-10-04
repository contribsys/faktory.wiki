Faktory 0.9 completely overhauls Faktory's storage to use Redis instead of RocksDB.  To make this change more gradual, I'm releasing several betas for people to test.

## How it Works

Faktory starts a private copy of Redis as a child process.  This Redis does not listen on TCP but uses a named socket for security, reliability and speed.

* If Redis crashes, Faktory will crash also.  This is a Good Thing™ as Faktory can't get out of sync with Redis or "half-perform" an operation for a worker. Systemd will restart the process. With Docker, use `docker run --restart always` to restart a crashed container.  In practice, I've never seen a Redis stable release crash.
* Faktory's storage directory (default: `/var/lib/faktory/db`) will hold three things: faktory.rdb (the actual data), redis.log (Redis's logfile) and redis.sock (the named socket to connect to Redis).

