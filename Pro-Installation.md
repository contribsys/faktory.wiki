## Installation

If you have any problems, please [open an issue](https://github.com/contribsys/faktory/issues/new) so I can help and improve things!

### OSX

Each [Faktory release](https://github.com/contribsys/faktory/releases) has a corresponding Faktory Pro OSX binary available.  You can replace the Homebrew OSS `faktory` binary with Faktory Pro's `faktory` in order to test drive the commercial functionality.  Note that the production environment (`-e production`) requires a valid license so you can only use it in development mode.

```shell
tar xjf faktory-pro*.osx.tbz
cp ./faktory /usr/local/bin
/usr/local/bin/faktory --help
```

### Docker

Login to the commercial Docker repository with your credentials:

```
$ docker login docker.contribsys.com
Username: <your username>
Password: <your password>

$ docker pull docker.contribsys.com/contribsys/faktory-pro:1.2.0
1.2.0: Pulling from contribsys/faktory-pro
Digest: sha256:8edd1cf6f1d6cae7848133bad3cf92b8be61a4fcf29c94a266125585bc9f3a96
Status: Image is up to date for docker.contribsys.com/contribsys/faktory-pro:1.2.0
docker.contribsys.com/contribsys/faktory-pro:1.2.0
```

Now run that image just like you run the OSS Docker image.  You will need to mount the license
file like `-v /path/to/mylicense:/etc/faktory/license` or you can mount the entire Faktory configuration like `-v /path/to/faktory/config:/etc/faktory` where the directory contains your license file and all the config TOML in the `conf.d` subdirectory.

### Linux

Faktory Pro provides a Debian package, appropriate for use in any modern Debian flavor, with Ubuntu 16.04 and 18.04 officially supported.  Upon purchase, you will be emailed a username/password combination.  You will use this to access the Faktory Pro download site.  Since the site uses TLS, you will need to ensure your Linux machines can download packages via https:

```shell
sudo apt-get install -y apt-transport-https
```

Next, add `/etc/apt/sources.list.d/faktory.list`:

```shell
deb https://dl.contribsys.com/fpro/apt stable main
```

Then, add your credentials to `/etc/apt/auth.conf`:

```shell
machine dl.contribsys.com login $USERNAME password $PASSWORD
```

Now add our public key, update and install `faktory-pro`:

```shell
curl https://dl.contribsys.com/public.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y faktory-pro
```

It will replace any `faktory` package you already have installed.

Don't forget to put your license on the filesystem or in faktory's environment somehow.

```shell
echo "[your license data]" > /etc/faktory/license
```

## Building your own Docker image

**(This is obsolete with the new commercial Docker repo noted above)**

Faktory provides an OSS Docker image for all to use.  Faktory Pro is an enhanced Faktory binary so you can build your own Faktory Pro Docker image by replacing the binary:

### Step 1

Extract the Faktory Pro binary from the .deb:

```shell
apt download faktory-pro
ar -x faktory-pro*.deb
gunzip data.tar.gz
tar xvf data.tar ./usr/bin/faktory
```

### Step 2

Build the modified Docker image by creating this Dockerfile and running `docker build .`:

```Dockerfile
# Dockerfile
FROM contribsys/faktory:latest
COPY ./usr/bin/faktory /
COPY ./license /etc/faktory/license

EXPOSE 7419 7420
CMD ["/faktory", "-w", ":7420", "-b", ":7419", "-e", "development"]
```

(Adjust those CMD arguments as you wish.)  Tag the new image and push it to a private repo for your own internal use.


### Or Build a Faktory Pro Docker image in a single step

```Dockerfile
# Dockerfile

# Builds a Faktory Pro Docker image
# Provide your Faktory Pro username, password, and license

# defaults to sid-slim
ARG DEBIAN_VERSION

# defaults to latest
ARG FAKTORY_VERSION

########################
### STAGE 1: Builder ###
########################
FROM debian:${DEBIAN_VERSION:-sid-slim} AS builder

# required
ARG FAKTORY_PRO_USERNAME

# required
ARG FAKTORY_PRO_PASSWORD

# For a list of faktory pro versions, login to the following using your faktory pro credentials
# https://dl.contribsys.com/fpro/apt/dists/stable/main/binary-amd64/Packages
# defaults to latest
ARG FAKTORY_PRO_VERSION

RUN echo "debconf debconf/frontend select Noninteractive" | debconf-set-selections \
 && apt-get update \
 && apt-get -y install \
    binutils \
    ca-certificates \
    gnupg2 \
    software-properties-common \
 && echo "deb https://dl.contribsys.com/fpro/apt stable main" > /etc/apt/sources.list.d/faktory.list \
 && echo "machine dl.contribsys.com login ${FAKTORY_PRO_USERNAME} password ${FAKTORY_PRO_PASSWORD}" > /etc/apt/auth.conf \
 && APT_KEY_DONT_WARN_ON_DANGEROUS_USAGE=DontWarn apt-key adv --fetch-keys https://dl.contribsys.com/public.gpg \
 && apt-get update \
 && apt-get install -y faktory-pro=${FAKTORY_PRO_VERSION:-*} \
 && apt download faktory-pro \
 && ar -x faktory-pro*.deb \
 && gunzip data.tar.gz \
 && tar xvf data.tar ./usr/bin/faktory

########################
### STAGE 2: Bundler ###
########################
FROM contribsys/faktory:${FAKTORY_VERSION:-latest} AS bundler

# required
ARG FAKTORY_PRO_LICENSE

COPY --from=builder /usr/bin/faktory /
RUN echo "${FAKTORY_PRO_LICENSE}" >> /etc/faktory/license

EXPOSE 7419 7420
CMD ["/faktory", "-w", ":7420", "-b", ":7419", "-e", "development"]
```

Using the above Dockerfile, you can build you own faktory-pro Docker image.  Just pass in your Faktory Pro credentials (provided by contribsys).

```shell
docker build \
  -t faktory-pro \
  --build-arg FAKTORY_PRO_USERNAME=username_provided_by_contribsys \
  --build-arg FAKTORY_PRO_PASSWORD=password_provided_by_contribsys \
  --build-arg FAKTORY_PRO_LICENSE=license_provided_by_contribsys \
  --build-arg=FAKTORY_VERSION=1.1.0 \
  --build-arg=FAKTORY_PRO_VERSION=1.1.0-2 \
  --build-arg=DEBIAN_VERSION=sid-20191014-slim \
  .
```