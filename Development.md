Faktory's main target is 64-bit Linux.  There is a Vagrant setup in the root directory for building your own Faktory binary.

## Setup

1. Install [VirtualBox](https://www.virtualbox.org/) or another platform supported by Vagrant.
2. Run `vagrant up` to install and start the box (Ubuntu 16.04 LTS, by default).
3. Run `vagrant ssh` to connect to the box.
4. Run the following commands to perform one-time setup:
```
cd /vagrant
./setup.sh
```
5. If all went well, the Faktory source will be in `~/src/github.com/mperham/faktory` and you can now run `make test` or `make build`.  The result:

```
ubuntu@ubuntu-xenial:~/src/github.com/mperham/faktory$ make build && ls -l fak*
go build -o faktory cmd/main.go
-rwxr-xr-x 1 ubuntu ubuntu 12934000 Sep 23 19:44 faktory
```