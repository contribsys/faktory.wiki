Because Faktory is a server daemon which can listen on the network for connections, it must provide a secure, encrypted connection for clients.  The industry-standard way of doing this is with **TLS sockets**, the same thing your browser uses when using an HTTPS website.

Faktory requires TLS any time it is listening on a non-loopback interface (i.e. not localhost).  Unfortunately TLS is quite complex but I will try to make it as simple as possible for everyone.

## I am using an SSH tunnel between the Faktory clients and servers

Have Faktory listen on localhost only (`-b localhost:7419`), the clients can tunnel and connect to localhost.  The TLS requirement goes away.

## I already have a TLS certificate for my web server

Faktory will automatically use the cert if you link the files like so:

```
mkdir -p /etc/faktory/tls
chmod 770 /etc/faktory
chmod 770 /etc/faktory/tls
ln -s /my/server/cert.pem /etc/faktory/tls/cert.pem
ln -s /my/server/key.pem /etc/faktory/tls/key.pem
```

If your local OS trusts the cert, Faktory should support the cert.

## I'm only using Faktory locally for development

As long as Faktory is listening to localhost, TLS is not required.  Make sure Faktory is binding to localhost only.

## I'm using Faktory in production without a certificate

Ok, you will need to buy a cert (strongly recommended) or generate a self-signed out like this:

```
mkdir -p /etc/faktory/tls
chmod 770 /etc/faktory
chmod 770 /etc/faktory/tls
# TODO this still does not verify on the client as Go does not consider it a CA-signed cert
openssl req -x509 -newkey rsa:4096 -nodes -keyout /etc/faktory/tls/key.pem -out /etc/faktory/tls/cert.pem -days 3650 -subj "/CN=www.example.com"
```

You will want to edit that last argument as necessary.  The CN must match the hostname you are using to connect so if you are connecting to "faktory.acmecorp.com", use that as the CN.

## I'm binding Faktory to an internal-only NIC, so TLS is not necessary

Ok, use `-tls=0` to force disable TLS but remember that all your Faktory traffic, including the AHOY password, will be in the clear.