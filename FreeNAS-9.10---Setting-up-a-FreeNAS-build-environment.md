## Instructions for compiling FreeNAS and generating an installation ISO

### Step 1 - Install FreeBSD 10.x (latest)

Compiling FreeNAS requires a working FreeBSD 10.3 system.  Using a Virtual Machine (VM) is fine.

Install FreeBSD 10.3, using the defaults for everything except the packages to install in the "Distribution Select" screen.

In that screen, unselect everything except "lib32" as shown in the following screenshot:

![System components to install](https://github.com/justinclift/freenas-build-screenshots/raw/master/9.10/001-fbsd_packages_to_install.png)

Once the FreeBSD install process is complete, let it reboot, then login as root.

Run the ifconfig command to obtain its IP address:

![Run ifconfig to get IP](https://github.com/justinclift/freenas-build-screenshots/raw/master/9.10/002-get_ip_address.png)

From here on we'll do everything connected to the FreeBSD machine using SSH. :)

### Step 2 - Update the FreeBSD system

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
```

Update the FreeBSD base system by running `freebsd-update fetch`, then `freebsd-update install`:

```
# freebsd-update fetch
src component not installed, skipped
Looking up update.FreeBSD.org mirrors... 4 mirrors found.
Fetching metadata signature for 10.3-RELEASE from update5.freebsd.org... done.
Fetching metadata index... done.
Inspecting system... done.
Preparing to download files... done.
Fetching 62 patches.....10....20....30....40....50....60. done.
Applying patches... done.

The following files will be updated as part of updating to 10.3-RELEASE-p3:
/bin/freebsd-version
/boot/kernel/kernel
/boot/kernel/kernel.symbols
/boot/kernel/zfs.ko
[...]
/var/db/etcupdate/current/etc/mail/sendmail.cf
/var/db/etcupdate/current/etc/mail/submit.cf
/var/db/mergemaster.mtree
```

```
# freebsd-update install
src component not installed, skipped
Installing updates... done.
```

Now reboot, so the newly downloaded system is active:

```
# reboot
```

### Step 3 - Download FreeNAS source

Login remotely as your user, then change to the root user using su:

```
$ ssh -l jc 192.168.215.188
Password for jc@freenas-build.example.org:
Last login: Thu May 19 19:50:35 2016 from 192.168.215.1
FreeBSD 10.3-RELEASE-p3 (GENERIC) #0: Tue May 17 08:43:55 UTC 2016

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

Install the build time dependencies for FreeNAS 9.10 using this command:

```
# pkg install ports-mgmt/poudriere-devel devel/git sysutils/cdrtools archivers/pxz lang/python \
lang/python27 lang/python3 lang/python34 sysutils/grub2-pcbsd sysutils/xorriso devel/gmake www/npm012 \
textproc/py-sphinx_numfig
```

It will give a list of packages wanting to be installed.  Agree to that, then wait for it to finish:

```
# pkg install ports-mgmt/poudriere-devel devel/git sysutils/cdrtools archivers/pxz lang/python \
? lang/python27 lang/python3 lang/python34 sysutils/grub2-pcbsd sysutils/xorriso devel/gmake www/npm012 \
? textproc/py-sphinx_numfig
The package management tool is not yet installed on your system.
Do you want to fetch and install it now? [y/N]: y
Bootstrapping pkg from pkg+http://pkg.FreeBSD.org/FreeBSD:10:amd64/quarterly, please wait...
Verifying signature with trusted certificate pkg.freebsd.org.2013102301... done
Installing pkg-1.7.2...
Extracting pkg-1.7.2: 100%
Updating FreeBSD repository catalogue...
Fetching meta.txz: 100%    944 B   0.9kB/s    00:01    
Fetching packagesite.txz: 100%    5 MiB   2.8MB/s    00:02    
Processing entries: 100%
FreeBSD repository update completed. 25088 packages processed.
Updating database digests format: 100%
The following 55 package(s) will be affected (of 0 checked):

New packages to be INSTALLED:
	poudriere-devel: 3.1.99.20160216
	git: 2.7.4_1
	cdrtools: 3.01
	pxz: 0.20141018_1
	python: 2.7_2,2
	python27: 2.7.11_2
	python3: 3_3
	python34: 3.4.4_2
	grub2-pcbsd: 2.02q_8
	xorriso: 1.3.4_5
	gmake: 4.1_2
	npm012: 2.14.7_1
	py27-sphinx_numfig: r13
	expat: 2.1.0_3
	p5-Error: 0.17024
	perl5: 5.20.3_12
	cvsps: 2.1_1
	p5-Authen-SASL: 2.16_1
	p5-Digest-HMAC: 1.03_1
	p5-GSSAPI: 0.28_1
	curl: 7.48.0_1
	ca_root_nss: 3.22.2
	p5-Net-SMTP-SSL: 1.03
	p5-IO-Socket-SSL: 2.024
	p5-Net-SSLeay: 1.72
	p5-IO-Socket-IP: 0.37
	p5-Socket: 2.021
	p5-Mozilla-CA: 20160104
	gettext-runtime: 0.19.7
	indexinfo: 0.2.4
	gcc: 4.8.5_2
	mpc: 1.0.3
	gmp: 5.1.3_3
	mpfr: 3.1.3_1
	binutils: 2.25.1_1,1
	gcc-ecj: 4.5
	python2: 2_3
	libffi: 3.2.1
	freetype2: 2.6.3
	libisofs: 1.4.2
	libburn: 1.4.2.pl01
	node012: 0.12.14
	py27-sphinx: 1.3.1_2
	py27-snowballstemmer: 1.2.0_1
	py27-pystemmer: 1.3.0_1
	py27-setuptools27: 20.0
	py27-six: 1.10.0
	py27-sphinx_rtd_theme: 0.1.9
	py27-alabaster: 0.7.6
	py27-pygments: 2.1
	py27-docutils: 0.12
	py27-Babel: 2.2.0_1
	py27-pytz: 2016.1,1
	py27-Jinja2: 2.8
	py27-MarkupSafe: 0.23

The process will require 720 MiB more space.
139 MiB to be downloaded.

Proceed with this action? [y/N]: y
Fetching poudriere-devel-3.1.99.20160216.txz: 100%  642 KiB 657.1kB/s    00:01
Fetching git-2.7.4_1.txz: 100%    4 MiB   3.7MB/s    00:01
Fetching cdrtools-3.01.txz: 100%  755 KiB 773.0kB/s    00:01
Fetching pxz-0.20141018_1.txz: 100%   14 KiB  14.4kB/s    00:01
Fetching python-2.7_2,2.txz: 100%    996 B   1.0kB/s    00:01
Fetching python27-2.7.11_2.txz: 100%   10 MiB   5.3MB/s    00:02
[...]
```

Now grab the FreeNAS builder:

```
# git clone https://github.com/freenas/freenas-build.git
Cloning into 'freenas-build'...
remote: Counting objects: 4815, done.
remote: Total 4815 (delta 0), reused 0 (delta 0), pack-reused 4815
Receiving objects: 100% (4815/4815), 596.61 KiB | 429.00 KiB/s, done.
Resolving deltas: 100% (3234/3234), done.
Checking connectivity... done.
```

Change into that cloned source directory, then retrieve the source code building FreeNAS.  Depending upon your internet connection speed, it might take a while:

```
# cd freenas-build
# make checkout PROFILE=freenas9
[0:00:00] ==> NOTICE: Selected profile: freenas9
[0:00:00] ==> Checking build environment...
[0:00:00] ==> Build environment is OK
[0:00:00] ==> Checkout: freenas -> freenas
Cloning into 'freenas'...
remote: Counting objects: 164533, done.
remote: Compressing objects: 100% (283/283), done.
remote: Total 164533 (delta 137), reused 0 (delta 0), pack-reused 164185
Receiving objects: 100% (164533/164533), 440.70 MiB | 3.90 MiB/s, done.
Resolving deltas: 100% (107895/107895), done.
Checking connectivity... done.
[0:02:06] ==> Checkout: trueos -> trueos
Cloning into 'trueos'...
remote: Counting objects: 2176681, done.
remote: Compressing objects: 100% (157/157), done.
Receiving objects:  11% (252622/2176681), 111.44 MiB | 1.34 MiB/s
[...]
```

### Step 4 - Compile FreeNAS 9.10

Now you're ready to compile FreeNAS 9.10:

```
# make release PROFILE=freenas9
```