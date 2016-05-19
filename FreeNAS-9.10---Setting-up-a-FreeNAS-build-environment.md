## Instructions for compiling FreeNAS and generating an installation ISO

### 1. Step 1 - Install FreeBSD 10.x (latest)

Compiling FreeNAS requires a working FreeBSD 10.3 system.  Using a Virtual Machine (VM) is fine.

Install FreeBSD 10.3, using the defaults for everything except the packages to install in the "Distribution Select" screen.

In that screen, unselect everything except "lib32" as shown in the following screenshot:

![System components to install](https://github.com/justinclift/freenas-build-screenshots/raw/master/9.10/001-fbsd_packages_to_install.png)

Once the FreeBSD install process is complete, let it reboot, then login as root.

Run the ifconfig command to obtain its IP address:

![Run ifconfig to get IP](https://github.com/justinclift/freenas-build-screenshots/raw/master/9.10/002-get_ip_address.png)

From here on we'll do everything connected to the FreeBSD machine using SSH. :)

### 2. Step 2 - Update the FreeBSD system

Login remotely as your user, then change to the root user using su:

```
$ ssh -l jc 192.168.215.188
Password for jc@freenas-build.example.org:
Last login: Thu May 19 17:55:04 2016
FreeBSD 10.3-RELEASE (GENERIC) #0 r297264: Fri Mar 25 02:10:02 UTC 2016

Welcome to FreeBSD!

Release Notes, Errata: https://www.FreeBSD.org/releases/
Security Advisories:   https://www.FreeBSD.org/security/
FreeBSD Handbook:      https://www.FreeBSD.org/handbook/
FreeBSD FAQ:           https://www.FreeBSD.org/faq/
Questions List: https://lists.FreeBSD.org/mailman/listinfo/freebsd-questions/
FreeBSD Forums:        https://forums.FreeBSD.org/

Documents installed with the system are in the /usr/local/share/doc/freebsd/
directory, or can be installed later with:  pkg install en-freebsd-doc
For other languages, replace "en" with a language code like de or fr.

Show the version of FreeBSD installed:  freebsd-version ; uname -a
Please include that output and any error messages when posting questions.
Introduction to manual pages:  man man
FreeBSD directory layout:      man hier

Edit /etc/motd to change this login announcement.
$ su -
Password:
root@freenas-build:~ #
```