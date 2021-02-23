Faktory Enterprise can use a remote Redis instance.

## Configuration

To use a remote instance, pass in a REDIS_URL environment variable to Faktory.

```
REDIS_URL=redis://redis.example.com /usr/bin/faktory
```

That's it. The /debug page will show the REDIS_URL value being used and report the RTT to the Redis instance for performance monitoring and tuning purposes.

## Notes

* RTT is very important and should be kept below 1000 µs for good performance.
* Redis should be configured with the `noeviction` maxmemory-policy or else it can throw away random Faktory data when overloaded, which will cause mysterious errors.
* Faktory cannot share a Redis database with other instances of Faktory, Sidekiq or any other app.