Faktory uses a local copy of Redis to maintain and persist job data but does not expose it via TCP for security and support reasons.  Faktory Pro can configure Redis to listen on a port, allowing replicas, remote access and other operational activities.  To do this, you set `FAKTORY_REDIS_PORT=16379` (or whichever port you want).

> **WARNING**: Faktory's Redis must not be shared with any other application or infrastructure. It should be treated as read only if Faktory is running.

The gateway port is not reconfigurable at runtime.  If you want to enable or disable it, you must restart Faktory.