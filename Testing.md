### Web access 

<http://192.168.7.2/bone101/Support/bone101/>

### SSH

When using 'ssh' with the provided image, the username is 'debian' and the password is 'temppwd'.


### Configure WiFi

<https://www.fis.gatech.edu/how-to-configure-bbw-wifi/>

### Ubuntu

```sh
nm-connection-editor
```

## Release

Current software (installed via SD card)
```
debian@beaglebone:~$ uname -a
Linux beaglebone 4.4.59-ti-r96 #1 SMP Tue Apr 4 17:39:20 UTC 2017 armv7l GNU/Linux

ebian@beaglebone:~$ cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 8 (jessie)"
NAME="Debian GNU/Linux"
VERSION_ID="8"
VERSION="8 (jessie)"
ID=debian
HOME_URL="http://www.debian.org/"
SUPPORT_URL="http://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

debian@beaglebone:~$ cat /etc/issue
Debian GNU/Linux 8 \n \l

BeagleBoard.org Debian Image 2017-04-09

Support/FAQ: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian

default username:password is [debian:temppwd]

```


```
ebian@beaglebone:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 8.11 (jessie)
Release:	8.11
Codename:	jessie
debian@beaglebone:~$
```

## Flashing

<https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Flashing_eMMC>


