## Instructions for compiling FreeNAS 9.10 or 10 to generate an installation ISO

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

Update the system by running `freebsd-update fetch`, then `freebsd-update install`:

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

Now reboot, so the updated files are active:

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

Run this command to install the packages needed for building FreeNAS:

```
# pkg install ports-mgmt/poudriere-devel devel/git sysutils/cdrtools \
  archivers/pxz lang/python lang/python27 lang/python3 lang/python34 \
  sysutils/grub2-pcbsd sysutils/grub2-efi sysutils/xorriso devel/gmake www/npm012 \
  textproc/py-sphinx_numfig
```

It will give a list of packages it wants to install.  Agree to that, then wait for it to finish:

```
# pkg install ports-mgmt/poudriere-devel devel/git sysutils/cdrtools \
  archivers/pxz lang/python lang/python27 lang/python3 lang/python34 \
  sysutils/grub2-pcbsd sysutils/xorriso devel/gmake www/npm012 \
  textproc/py-sphinx_numfig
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

Now grab FreeNAS-build:

```
# git clone https://github.com/freenas/freenas-build.git
Cloning into 'freenas-build'...
remote: Counting objects: 4815, done.
remote: Total 4815 (delta 0), reused 0 (delta 0), pack-reused 4815
Receiving objects: 100% (4815/4815), 596.61 KiB | 429.00 KiB/s, done.
Resolving deltas: 100% (3234/3234), done.
Checking connectivity... done.
```

Change into the new `freenas-build` directory, then run the appropriate `make checkout` command to download the FreeNAS (and dependencies) source code:

* For FreeNAS 10, use `make checkout`
* For FreeNAS 9.10, use `make checkout PROFILE=freenas9`

Depending upon your internet connection speed, this might take a while:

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
Checking connectivity... done.
[0:19:37] ==> Checkout: zfsd -> zfsd
Cloning into 'zfsd'...
remote: Counting objects: 550, done.
remote: Total 550 (delta 0), reused 0 (delta 0), pack-reused 550
Receiving objects: 100% (550/550), 266.29 KiB | 0 bytes/s, done.
Resolving deltas: 100% (219/219), done.
Checking connectivity... done.
```

### Step 4 - Compile FreeNAS

Now you're ready to compile FreeNAS using the appropriate `make release` command:

* For FreeNAS 10, use `make release`
* For FreeNAS 9.10, use `make release PROFILE=freenas9`

This will likely take a fair while too, possibly several hours:

```
# make release PROFILE=freenas9
[0:00:00] ==> NOTICE: Selected profile: freenas9
[0:00:01] ==> Checking build environment...
[0:00:01] ==> Build environment is OK
[0:00:03] ==> Sandbox is fully checked out
Doing executing target release on host: freenas-build.example.org
Build directory: /root/freenas-build
script -a /root/freenas-build/_BE/release.build.log make -f /root/freenas-build/Makefile.inc1 build
Script started, output file is /root/freenas-build/_BE/release.build.log
[0:00:04] ==> Building world from /root/freenas-build/_BE/trueos
[0:00:04] ==> Log file: /root/freenas-build/_BE/objs/logs/buildworld
[...]
xorriso : UPDATE :  7.74% done
xorriso : UPDATE :  61.14% done
xorriso : UPDATE :  87.33% done
xorriso : UPDATE :  99.45% done
ISO image produced: 210118 sectors
Written to medium : 210118 sectors at LBA 0
Writing to 'stdio:/root/freenas-build/_BE/objs/FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso' completed successfully.


Script done, output file is /root/freenas-build/_BE/release.build.log
script -a /root/freenas-build/_BE/release.build.log /root/freenas-build/build/tools/create-release-distribution.py
Script started, output file is /root/freenas-build/_BE/release.build.log
[2:35:47] ==> Moving installation disk ISO to release directory
[2:35:47] ==> ISO path: /root/freenas-build/_BE/release/FreeNAS-9.10-MASTER-201605191924/x64
[2:35:47] ==> Moving installation disk ISO to release directory
[2:35:47] ==> ISO path: /root/freenas-build/_BE/release/FreeNAS-9.10-MASTER-201605191924/x64

Script done, output file is /root/freenas-build/_BE/release.build.log
script -a /root/freenas-build/_BE/release.build.log /root/freenas-build/build/tools/create-upgrade-distribution.py
Script started, output file is /root/freenas-build/_BE/release.build.log

Script done, output file is /root/freenas-build/_BE/release.build.log
```

Change to the directory given in the "Moving installation disk ISO to release
directory" line above.  Yours will likely have a different timestamp than mine:

```
# cd /root/freenas-build/_BE/release/FreeNAS-9.10-MASTER-201605191924/x64
# ls -la
ls -la
total 485328
drwxr-xr-x  2 root  wheel        512 May 19 23:00 .
drwxr-xr-x  3 root  wheel        512 May 19 23:00 ..
-rw-r--r--  1 root  wheel   66414452 May 19 22:54 FreeNAS-9.10-MASTER-201605191924-5fe0c83.debug.txz
-rw-r--r--  1 root  wheel        156 May 19 22:54 FreeNAS-9.10-MASTER-201605191924-5fe0c83.debug.txz.sha256
-rw-r--r--  1 root  wheel  430321664 May 19 23:00 FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso
-rw-r--r--  1 root  wheel        150 May 19 23:00 FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso.sha256
```

The .iso file is what you want.  Use scp to copy it to your local PC:

```
# scp FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso jc@10.10.10.10:ISOs/
Password:
FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso   100%  410MB  37.3MB/s   00:11    
```

### Step 5 - Write ISO to flash drive

You can write the ISO file directly to a USB flash drive using dd:

```
$ sudo dd if=FreeNAS-9.10-MASTER-201605191924-5fe0c83.iso of=[your-USB-drive] bs=64k
Password:
6566+1 records in
6566+1 records out
430321664 bytes transferred in 83.660888 secs (5143642 bytes/sec)
```

Alternatively, the same ISO file can be written to CD/DVD using your preferred recording software.

Once the dd (or CD/DVD recording) has completed, you're ready to install FreeNAS. 😀 

### Epilogue - Updating the source tree

Whenever you want to create an updated FreeNAS ISO, using newer source code, it's really easy.

You just need to run the appropriate `make update` command from the `freenas-build` directory:

* For FreeNAS 10, use `make update`
* For FreeNAS 9.10, use `make update PROFILE=freenas9`

Like this, for updating the FreeNAS 9.10 source:

```
# make update PROFILE=freenas9
[0:00:00] ==> NOTICE: Selected profile: freenas9
[0:00:00] ==> Checking build environment...
[0:00:00] ==> Build environment is OK
Already up-to-date.
[0:00:02] ==> Checkout: freenas -> freenas
Current branch master is up to date.
[0:00:03] ==> Checkout: trueos -> trueos
Current branch freebsd10 is up to date.
[0:00:06] ==> Checkout: ports -> ports
Current branch branches/2016Q2 is up to date.
[0:00:11] ==> Checkout: py-licenselib -> py-licenselib
Current branch master is up to date.
[0:00:11] ==> Checkout: py-libzfs -> py-libzfs
Current branch master is up to date.
[0:00:12] ==> Checkout: py-bsd -> py-bsd
Current branch master is up to date.
[0:00:12] ==> Checkout: samba -> samba
Current branch v4-3-stable is up to date.
[0:00:14] ==> Checkout: zfsd -> zfsd
Current branch master is up to date.
```

Then compile FreeNAS again, using the instructions from [Step 4](https://github.com/freenas/freenas-build/wiki/FreeNAS-9.10---10-—-Setting-up-a-FreeNAS-build-environment#step-4---compile-freenas).