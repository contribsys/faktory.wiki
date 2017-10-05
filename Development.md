Faktory's main target is 64-bit Linux.  There is a Vagrant setup in the root directory for building your own Faktory binary.

## Setup

0. Clone this repo locally.
1. Install [VirtualBox](https://www.virtualbox.org/) or another platform supported by Vagrant.
2. Run `vagrant up` to install and start the box (Ubuntu 16.04 LTS, by default).
3. Run `vagrant ssh` to connect to the box.
4. Run the following commands to perform one-time setup:
```
cd /vagrant
./setup.sh
```
This command will take about 10 minutes.


If all went well, the Faktory source will be in `/vagrant` and you can now run `make test` or `make build`.

You can run the server with `make run`.  Assuming you are using OSX, Vagrant will forward the API and web ports to 17419 and 17420 on OSX.  You can point your web browser in OSX to `localhost:17420` to see the Web UI running on the Linux container in Vagrant.  This makes it easy to make and see modifications to the Web UI.  Unfortunately you will need to restart the server for every change you make as everything is compiled into the binary.