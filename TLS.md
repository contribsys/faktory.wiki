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

## I'm only using Faktory locally for development

As long as Faktory is listening to localhost, TLS is not required.  Make sure Faktory is binding to localhost only.

## I'm using Faktory in production without a certificate

Ok, you will need to buy a cert or generate a self-signed out like this:

```
mkdir -p /etc/faktory/tls
chmod 770 /etc/faktory
chmod 770 /etc/faktory/tls
openssl req -x509 -newkey rsa:4096 -nodes -keyout /etc/faktory/tls/key.pem -out /etc/faktory/tls/cert.pem -days 3650 -subj "/CN=www.example.com"
```

You will want to edit that last argument as necessary.
