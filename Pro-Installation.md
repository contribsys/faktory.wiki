## Installation

Please note that Faktory and Faktory Pro are still very young.  If you have any problems, please [open an issue](https://github.com/contribsys/faktory/issues/new) so I can help and improve things!

### OSX

Each [Faktory release](https://github.com/contribsys/faktory/releases) has a corresponding Faktory Pro OSX binary available.  You can replace the Homebrew OSS `faktory` binary with Faktory Pro's `faktory` in order to test drive the commercial functionality.  Note that the production environment (`-e production`) requires a valid license so you can only use it in development mode.

```
tar xjf faktory-pro*.osx.tbz
cp ./faktory /usr/local/bin
/usr/local/bin/faktory --help
```

### Linux

Faktory Pro is distributed as a Debian package, appropriate for use in any modern Debian flavor, with Ubuntu 16.04 and 18.04 officially supported.  Upon purchase, you will be emailed a username/password combination.  You will use this to access the Faktory Pro download site.  Since the site uses TLS, you will need to ensure your Linux machines can download packages via https:

```
sudo apt-get install -y apt-transport-https
```

Next, add `/etc/apt/sources.list.d/faktory.list`:

```
deb https://dl.contribsys.com/fpro/apt stable main
```

Then, add your credentials to `/etc/apt/auth.conf`:

```
machine dl.contribsys.com login $USERNAME password $PASSWORD
```

Now add our public key, update and install `faktory-pro`:

```
curl https://dl.contribsys.com/public.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y faktory-pro
```

It will replace any `faktory` package you already have installed.

Don't forget to put your license on the filesystem or in faktory's environment somehow.

```
echo "[your license data]" > /etc/faktory/license
```

## Docker

Faktory provides an OSS Docker image for all to use.  Faktory Pro is an enhanced Faktory binary so you can build your own Faktory Pro Docker image by replacing the binary:

### Step 1

Extract the Faktory Pro binary from the .deb:

```sh
apt download faktory-pro
ar -x faktory-pro*.deb
tar -xjf data.tar.bz2 ./usr/bin/faktory
```

### Step 2

Build the modified Docker image by creating this Dockerfile and running `docker build .`:

```docker
# Dockerfile
FROM contribsys/faktory:latest
COPY ./usr/bin/faktory /
COPY ./license /etc/faktory/license

EXPOSE 7419 7420
CMD ["/faktory", "-w", ":7420", "-b", ":7419", "-e", "development"]
```

(Adjust those CMD arguments as you wish.)  Tag the new image and push it to a private repo for your own internal use.
