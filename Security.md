There are two aspects of security to consider.

## Encryption via TLS

If your use case requires TLS, we recommend putting stunnel or spiped "in front of" Faktory.  For instance, here's how to build a Docker container with a stunnel frontend: <https://dzone.com/articles/using-honcho-to-create-a-multi-process-docker-cont>.

You can configure the Go and Ruby clients to use TLS by including `tls` in the URL scheme:

```
tcp+tls://myhost.example.com:7419
```

## Authentication

Faktory uses a global password to verify client connections.  When connecting, the server immediately sends a HI challenge with a nonce.  All clients must send a HELLO command to Faktory with a `pwdhash` attribute based on that nonce.

The password is passed to the Faktory clients in the URL: `tcp://:mypassword@some-hostname.example.com:7419`

### Password Configuration

Faktory looks for a password in the FAKTORY_PASSWORD environment variable or in `/etc/faktory/password`.

### Web UI

If Faktory is configured to use a password, the Web UI also enables HTTP Basic Auth with that same password.  The username can be any value.