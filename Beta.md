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