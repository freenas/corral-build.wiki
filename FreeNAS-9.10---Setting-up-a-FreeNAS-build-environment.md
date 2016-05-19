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
#
```

Change to the /usr directory, then remove the `doc`, `ports`, and `source` directories if they exist:

```
# cd /usr/
# ls -la
total 96
drwxr-xr-x  15 root  wheel    512 May 19 17:52 .
drwxr-xr-x  18 root  wheel   1024 May 19 17:58 ..
drwxr-xr-x   2 root  wheel   8192 May 19 17:49 bin
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 games
drwxr-xr-x   3 root  wheel    512 May 19 17:52 home
drwxr-xr-x  55 root  wheel   6144 Mar 25 02:10 include
drwxr-xr-x   8 root  wheel  13824 Mar 25 02:11 lib
drwxr-xr-x   5 root  wheel  13824 May 19 17:49 lib32
drwxr-xr-x   6 root  wheel    512 Mar 25 02:10 libdata
drwxr-xr-x   8 root  wheel   1536 May 19 17:49 libexec
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 local
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 obj
drwxr-xr-x   2 root  wheel   5120 Mar 25 02:11 sbin
drwxr-xr-x  33 root  wheel   1024 Mar 25 02:10 share
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 src
# rm -rf doc ports src
# ls -la
total 92
drwxr-xr-x  14 root  wheel    512 May 19 19:30 .
drwxr-xr-x  18 root  wheel   1024 May 19 17:58 ..
drwxr-xr-x   2 root  wheel   8192 May 19 17:49 bin
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 games
drwxr-xr-x   3 root  wheel    512 May 19 17:52 home
drwxr-xr-x  55 root  wheel   6144 Mar 25 02:10 include
drwxr-xr-x   8 root  wheel  13824 Mar 25 02:11 lib
drwxr-xr-x   5 root  wheel  13824 May 19 17:49 lib32
drwxr-xr-x   6 root  wheel    512 Mar 25 02:10 libdata
drwxr-xr-x   8 root  wheel   1536 May 19 17:49 libexec
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 local
drwxr-xr-x   2 root  wheel    512 Mar 25 02:10 obj
drwxr-xr-x   2 root  wheel   5120 Mar 25 02:11 sbin
drwxr-xr-x  33 root  wheel   1024 Mar 25 02:10 share
#
```

Run the "portsnap fetch" command to retrieve the latest FreeBSD "ports" archive:

```
# portsnap fetch
Looking up portsnap.FreeBSD.org mirrors... 7 mirrors found.
Fetching public key from ec2-eu-west-1.portsnap.freebsd.org... done.
Fetching snapshot tag from ec2-eu-west-1.portsnap.freebsd.org... done.
Fetching snapshot metadata... done.
Fetching snapshot generated at Thu May 19 01:00:52 BST 2016:
36772f2fef86bfe3d20bdbb221fb7cf4139cd40f9696af100% of   70 MB 3216 kBps 00m22s
Extracting snapshot... done.
Verifying snapshot integrity... done.
Fetching snapshot tag from ec2-eu-west-1.portsnap.freebsd.org... done.
Fetching snapshot metadata... done.
Updating from Thu May 19 01:00:52 BST 2016 to Thu May 19 18:21:04 BST 2016.
Fetching 4 metadata patches... done.
Applying metadata patches... done.
Fetching 1 metadata files... done.
Fetching 3015 patches. 
(3015/3015) 100.00%  done.                                       
done.
Applying patches... 
done.
Fetching 2 new ports or files... done.
```

Now unpack it, so it can be used (this will take a while):

```
# portsnap extract
/usr/ports/.arcconfig
/usr/ports/.gitattributes
/usr/ports/.gitignore
/usr/ports/CHANGES
/usr/ports/CONTRIBUTING.md
/usr/ports/COPYRIGHT
/usr/ports/GIDs
/usr/ports/Keywords/desktop-file-utils.ucl
/usr/ports/Keywords/fc.ucl
[...]
/usr/ports/x11/yad/
/usr/ports/x11/yakuake-kde4/
/usr/ports/x11/yalias/
/usr/ports/x11/yeahconsole/
/usr/ports/x11/yelp/
/usr/ports/x11/zenity/
Building new INDEX files... done.
#
```

