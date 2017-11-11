If you want to install binaries, see below.  If you want to check out the source and build it yourself, please see the [[Development]] wiki page.

# Docker

A Docker image is available here: [[https://hub.docker.com/r/contribsys/faktory/]].  Install it per the directions there.

Visit http://localhost:7420/ in your browser to view the web dashboard.

# Linux

Faktory RPM/DEB binary packages will soon be available via PackageCloud.io.  You can run Faktory today via the Vagrant boxes in `build/{centos,ubuntu}`.

Want another method?  [Open an issue](../issues/) and let us know.

# OSX

For now we have a [custom tap](https://github.com/contribsys/homebrew-faktory) since Faktory is still under active development.

```
> brew tap contribsys/faktory
> brew install faktory
[2 minutes pass]
> faktory
Faktory 0.5.0
Copyright © 2017 Contributed Systems LLC
Licensed under the GNU Public License 3.0
INFO[2017-10-26T20:15:27.084551559-07:00] Initializing storage at /Users/mikeperham/.faktory/db 
INFO[2017-10-26T20:15:27.106333222-07:00] Now listening at localhost:7419, press Ctrl-C to stop 
INFO[2017-10-26T20:15:27.106401589-07:00] Web server now listening on port 7420
```