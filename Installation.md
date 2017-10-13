If you want to install binaries, see below.  If you want to check out the source and build it yourself, please see the [[Development]] wiki page.

# Linux

1. Add the packagecloud.io repo for your Linux flavor, deb or rpm.

```
https://packagecloud.io/install/repositories/contribsys/inspeqtor/script.<type>.sh
```

2. Install the binary:

```
sudo (yum/apt-get) install faktory
```

**Rant**: Gotta love that schism between DEB and RPM that continues to divide the community!  Heaven forbid they recognize that the two systems are semantically identical.

# OSX

For now you need to follow the directions on [[Development]].  [Care to help with Homebrew?](../issues/10)