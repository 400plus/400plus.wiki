# Introduction #
Useful information for developers wanting to compile `400plus`.

# Toolchains #

## summon-arm-toolchain (this is the latest) ##

I'm using `summon-arm-toolchain` script initially written by Uwe Hermann, modified by Piotr Esden-Tempski and forked by Magic-Lantern guys. The toolchain needs to be compiled for soft-floats, the ML's script will compile it correctly. Please read the [32bit vs 64bit toolchain](#32bit-vs-64bit-toolchain) section, it's important.

Here is some short code to help you:
```
cd /tmp
hg clone https://bitbucket.org/hudson/magic-lantern
hg update unified
cd magic-lantern/toolchain
./summon-arm
```
At the end you should have the arm toolchain in it's own folder.

### 32bit vs 64bit toolchain ###

So it turns out that when your host system is 64bit and you have the toolchain compiled there, it will produce some rellocation errors on linking phase, when linking `400plus`. Adding `-mlong-calls` (or `-fPIC`) to the `CFLAGS` will fix the rellocation problems on 64bit host toolchain, but unfortunately will add about ~8kb (~11kb with `-fPIC`) to the `AUTOEXEC.BIN`file. We prefer to spend this extra KB into another features, instead of loosing them to the linker.

_Note: if someone finds a way to compile the toolchain in 64bit linux and get rid of rellocation errors and `-mlong-call`, **PLEASE DO TELL US!**_

So Edu came with the solution: you need 32bit toolchain to get rid of the rellocation errors and the `-mlong-calls`; for that purpose, you should use the chroot method below, or install a 32bit linux in a virtual machine. Then make the toolchain there, and transfer it to your 64bit host (in my case, I had to transfer a few extra libs with the toolchain and use `LD_LIBRARY_PATH=/path/to/extra/libs`).

Another solution would be to stay in the chroot/VM and compile `400Plus` there.

## chroot in 32bit Linux (Gentoo) from 64bit Linux host ##

This should be straight forward (copy/paste) HOWTO: read [this documentation](http://www.gentoo.org/proj/en/base/amd64/howtos/index.xml?part=1&chap=2) for more details. Then follow these steps to create and enter your cross environment:
```
cd /tmp
url="http://mirrors.kernel.org/gentoo/releases/x86/autobuilds"
wget $url/`curl $url/latest-stage3-i686.txt | tail -1`
mkdir /mnt/gentoo32
cd /mnt/gentoo32/
tar -xvjpf /tmp/stage3-i686-*.tar.bz2
# ### UNCOMMENT THE NEXT LINE ONLY IF YOUR HOST IS _NOT_ GENTOO ### #
# wget http://distfiles.gentoo.org/snapshots/portage-latest.tar.bz2 && tar xjf portage-lat* -C usr/
cp -L /etc/resolv.conf /mnt/gentoo32/etc/
$EDITOR /mnt/gentoo32/etc/make.conf #can be skipped
wget http://0xAF.org/chroot-gentoo32 -O ~/chroot-gentoo32.sh
chmod +x ~/chroot-gentoo32.sh
~/chroot-gentoo32.sh
```

If you can't download `chroot-gentoo32` script for some reason, see the end of this document for the source code. You should be in working inside a 32bit chroot now.

Now compile the toolchain (see above)... and use it in the chroot, or copy it to your host system.

## Fedora 16 in a Virtual Machine ##

This guide explains how to prepare a 32bit environment to cross-compile the source code; I had to follow this procedure as compilation was reporting inexplicable errors on my 64bit machine.

### Create a VM ###

I used Fedora 16 (64 bits) as the "host" OS, and Fedora 16 (32 bits) as the "guest" OS, for no other particular reason that it is what I am used to run; I downloaded the [Fedora 16 Desktop Edition 32 bit CD ISO](http://fedoraproject.org/en/get-fedora-options).

Basically, I followed the [Virtualization Quick Start guide](http://fedoraproject.org/wiki/Virtualization_Quick_Start) to create the virtual machine. Most relevant parameters for the emulation were: 4GB of disk space, 512 MB of RAM, 1 CPU. Select an i686 architecture (should work with a 64b arch, as long as you install a 32b OS) and use KVM if your processor supports it (it is way faster than the non-KVM alternative). Boot the VM, using the ISO downloaded previously, and install it to the (virtual) disk drive (there are no critical parameters here, just follow the installation assistant).

### Prepare the VM ###

No special preparation is required here, just update the software:
```
su -c "yum -y update"
su -c "yum -y update"
```
_Yes: it must be run twice, as the first update will only update the updater itself_. Then reboot (just the VM, not the computer) and install the required dependencies:
```
su -c "yum -y install gcc mpfr-devel libmpc-devel"
```

### Install the cross-compiler ###

Once you have your 32bit machine up and running, simply follow the instructions at [toolchains](#toolchains).

### Compile 400plus ###

You need to get the `400plus` source code from the [latest release](https://github.com/400plus/400plus/releases) You can also download the code directly from our repository at [GitHUB](https://github.com/400plus/400plus).

Finally, we are ready to compile `400plus`:
```
export PATH=/opt/arm-elf/bin/:$PATH
cd 400plus
make
```

If everything goes as expected, you will get a new and shiny `AUTOEXEC.BIN` file.

## Ubuntu ##

Our friend draekko has created a new build script for Ubuntu (tested only on Ubuntu 13.10 and 14.04) as well as required patches to recompile the toolchain on modern versions of Linux. Relevant files at [https://github.com/draekko/arm-462-toolchain-400plus](https://github.com/draekko/arm-462-toolchain-400plus) (relevant info in `build-toolchain-for-400plus.sh`). Same caveats for 64bit compiles as listed above.

# links #

* [Hack Installation procedure](https://github.com/400plus/400plus/wiki/Firmware-Hack-Installation).
* [CHDK forum thread for 400D/XTI development](http://chdk.setepontos.com/index.php?topic=3290.0).
* [VxWorks Programmer's Guide, Drivers API, OS Libraries and more](http://www.akae.cn/study/ebook/wrs/vx5.5/).

# chroot-gentoo32 #
```
#!/bin/bash

# change to appropriate dir
CHROOTDIR=/mnt/gentoo32

bind_dirs=(
	"/dev"
	"/dev/pts"
	"/dev/shm"
	"/proc"
	"/proc/bus/usb"
	"/sys"
	"/tmp"
	"/usr/portage" # this is only if your host is gentoo
)

# no need to change anything below this line

if [ $UID -ne 0 ]; then
	echo "need root... executing with su"
	su -c "$0 $*"
	exit
fi

mkdir -p $CHROOTDIR/usr/portage/

if [ ! -f $CHROOTDIR/root/.bashrc ]; then
	cp $CHROOTDIR/etc/skel/.bashrc $CHROOTDIR/root/.bashrc
	echo "source /etc/profile" &gt;&gt; $CHROOTDIR/root/.bashrc
	echo "env-update" &gt;&gt; $CHROOTDIR/root/.bashrc
	echo 'export PS1="[chroot] $PS1"' &gt;&gt; $CHROOTDIR/root/.bashrc
	echo 'export PATH=$PATH:/arm-elf-toolchain/bin/' &gt;&gt; $CHROOTDIR/root/.bashrc
fi

for (( x=0; x &lt; ${#bind_dirs[@]}; x++ )); do
	dir="${bind_dirs[$x]}"
	mount -o bind "$dir" "$CHROOTDIR/$dir"
done

if [ `uname -m` == x86_64 ]; then
	l32=linux32
fi

$l32 chroot $CHROOTDIR /bin/bash

for (( x=$((${#bind_dirs[@]} - 1)) ; x &gt;= 0; x-- )); do
	dir="${bind_dirs[$x]}"
	umount "$CHROOTDIR/$dir"
done
```