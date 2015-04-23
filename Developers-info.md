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

Another solution would be to stay in the chroot/VM and compile `400plus` there.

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
	echo "source /etc/profile" >> $CHROOTDIR/root/.bashrc
	echo "env-update" >> $CHROOTDIR/root/.bashrc
	echo 'export PS1="[chroot] $PS1"' >> $CHROOTDIR/root/.bashrc
	echo 'export PATH=$PATH:/arm-elf-toolchain/bin/' >> $CHROOTDIR/root/.bashrc
fi

for (( x=0; x < ${#bind_dirs[@]}; x++ )); do
	dir="${bind_dirs[$x]}"
	mount -o bind "$dir" "$CHROOTDIR/$dir"
done

if [ `uname -m` == x86_64 ]; then
	l32=linux32
fi

$l32 chroot $CHROOTDIR /bin/bash

for (( x=$((${#bind_dirs[@]} - 1)) ; x >= 0; x-- )); do
	dir="${bind_dirs[$x]}"
	umount "$CHROOTDIR/$dir"
done
```

# DESCRIPTION
Here one should be able to find some of our discoveries in the path of
development and reverse engineering. _(if I succeed in writing this file)_

---

# ACRONYMS
## Acronyms used in this documentation
* __BL__  = BootLoader
* __OFW__ = Original FirmWare (The original Canon's firmware)
* __WDT__ = WatchDogTimer
* __RO__  = Read Only
* __PIC__ = Position Independent Code

## Acronyms used by ___Canon___ in the __OFW__
* __FIO__ = FileIO

---

# INFORMATION
## Boot procedure
So the __BL__ loads our _AUTOEXEC.BIN_ into _0x800000_ address, then jumps
there to execute our code.
Unfortunately once our code is ran, we pretty soon initialize and start the
__OFW__.
The problem with the __OFW__ is that it will overwrite the beginning
(or the whole maybe?)
of this area (_0x800000_, where we are loaded) shortly after it is ran and
this happens while we are executed from there.
So we need to move away from this addresses as soon as possible.
The first thing we do when we are called by the __BL__ is to call our
__`COPY()`__ [_init.c_] routine (see [_entry.S_]). This routine will copy our
hack from _`0x800000`_ to _`0x7E0000`_.
As we are not compiled with __PIC__, our code is linked to run from
_`0x7E0000`_.  You can see this address in the _linker.script_ and _Makefile_
files.
Additionally while we are in our __`hack_taskcreate_Startup()`__ [_init.c_]
we've changed the "_to_" argument of the __`CreateMainHeap(from, to)`__ call,
from "`0x800000`" to "`0x800000 - 0x20000`".
This is so to keep the last _0x20000_ bytes (_128kb_), our hack, out of the
heap space, and this way to be safe from __OFW__'s and our heap allocations
(__`malloc()`__).

## image player stuff
0xF4B8 - there is a structure, offset 0x18 seems to be the
RealImagePosition, perhaps there are the zoom levels and other stuff for the
"PB IM" (playback image)

## DP Led blink
	eventproc_EdLedBlink();
	// or
	(*((int*)0xC0220000)) = 0x48; // led on (blink state)
	(*((int*)0xC0210014)) = 3; // make it blink

## VRAM buffers
Our display is 360x240. The buffers store YUV422 data.

Image VRAM (the one which is used in image player) is located:
// from: 0x412604    to: 0x4AA404    size: 0x97E00 (622080)
there are 2 buffers inside, with small data between...

Menu VRAM (the one which will be used for menus, like in ML):
	// from: 0x212D7C    to: 0x23D144    size: 0x2A3C8 (173000)

	// it seems the usable region (360x240) of the menu vram is:
	// from: 0x212D7C    to: 0x227EFC    size: 0x15180 (86400)
	// then there is some small data
	// and the buffer continues, (probably bmp buffer)
	// from: 0x227FC4    to: 0x23D144    size: 0x15180 (86400)

## Button addresses (thanks Sergei)
value:
button pressed: 0x20
button not pressed: 0x21

address:
JUMP: 0xC0220134
TRASH: 0xC0220130

## Message Queues
```
CreateMessageQueue returns pointer to a structure of this type I believe:
	struct {
		int messages_in_the_queue; // unread
		char * name_of_the_queue;
	}
```

## state machines
Alex (from ML) made some nice diagrams of [our state machines][]
  [our state machines]: http://a1ex.bitbucket.org/ML/states/400D-alt/index.html



---

# IDEAS
## bootflags, this is for the .fir enabler
```
	// FFFF5720 read_bootflag
	// FFFF5638 write_bootflag

	// diasble
	read_bootflag(0, buf);
	buf[1] = 0;
	write_bootflag(0, buf);

	// enable
	read_bootflag(0, buf);
	buf[1] = -1;
	write_bootflag(0, buf);


	// check the 350d bootflags enabler... their toggle routine is:
	read_bootflag(buf1, buf2);
	if (buf1[1] == 0)	buf1[1] = -1;
	else				buf1[1] = 0;
	write_bootflag(buf1, buf2);


	// chat with andrew:
	// if you study the 400d bootloader, the syntax is different
	// arg0 is either 0 or 1, it sets different flags
	// (always pass 0 though, didn't recognize the other flags)
```

## MMIO for buttons
we should be able to see the buttons on MMIO ports
the a540 camera (which is vxworks) sees them at:
```
	volatile long *mmio0 = (void*)0xc0220200;
	volatile long *mmio1 = (void*)0xc0220204;
	volatile long *mmio2 = (void*)0xc0220208;

	dst[0] = *mmio0;
	dst[1] = *mmio1;
	dst[2] = *mmio2 & 0xffff;
```

## force MF for lens (may be)
we can try setting `cameraMode->ef\_lens\_exist=0` to force, not sure if it
works.
but if it works, it could be useful for bracketing...

## HELP messages
make them show on key press (when over some menu item) zoom-in btn is good
candidate.
use dialog 64 (best), or 91 (or was it 98?), or 101

## MEMSPY - usability
Make memspy more usable, perhaps a menu for it would be nice.

## DPData debug
Catch changes to DPData with memspy or make a separate routine to catch the
changes... i.e. a copy of DPData (though there is one from canon) and a routine
which checks for differences between the original and the copy, then reports
them and update the copy buffer.

## Proxying unknown queues (just some untested food for thought)

Let's suppose there is some _hMessageQueue_ we know about and want to
intercept, but we do not know what routine reads that queue, or just do not
want to disassemble it. However, we can be pretty sure that the firmware will
do something similar to this (example extracted form _main_ctrl_):
```
	// code should be indented one tab right.
	firmware_routine() {
		while (TRUE) {
			ReceiveMessageQueue(hMessageQueue, &message, 0);

			// do something about "message"
		}
	}
```
Now, we could insert a proxy, that will read all messages in that queue before
they reach _firmware_routine_, like this:
```
	proxy_routine() {
		int *hOutputQueue = CreateMessageQueue("ProxyQueue", param); // [1]
		int *hInputQueue  = hMessageQueue; // take the original queue

		hMessageQueue  = hOutputQueue; // replace the original queue with our output queue

		while (TRUE) {
			ReceiveMessageQueue(hInputQueue, &message, 0);

			// do something about "message"

			PostMessageQueue(hOutputQueue, message, forever); // [2]
		}

		// [1]: What's "param" here exactly?
		// [2]: Should "forever" be set to TRUE?
	}
```
Obviously, that proxy should be launched as a separate task:
```
	hijack_routine() {
		CreateTask("ProxyTask", prio, stack_size, proxy_routine, parm); //[3]
		// [3] Decide values missing values
	}
```



// 0xAF:
Ok, I did not found a way to steal the queue, it just dont work, perhaps I'm
not doing it in the right way.

What I found so far is that there is no problem to `ReceiveMessageQueue(someQ);`
in parallel with the original task.
i.e.
we start a separate task and call:
	`ReceiveMessageQueue(hMainMessQueue, &msg, 0);`
and we receive the same events as the original MainCtrl task.
this is still a good way to catch if something is happening.

i will continue my investigations...

// 0xAF:
now while i'm reading what i've done there, i think i did not dereferenced
the hMainMessQueue and this is the problem... should be checked again.

## try to get the booting logs from the beginning
Use the blinking driver for vxworks from owerlord as base.
Probably make another driver, which just stores messages to big buffer
(32/64kb) then at the __`task_Startup()`__ write the booting log to the CF.

## Doxygen comments in code
Comment the code with doxygen comments.

## Auto-Protect option
Check if it's possible to make the files _Read-Only_ (with __RO__ attribute)
on-the-fly. This will protect them from deleting with <_Erase_> and
<_Erase all_>. I suppose the __OFW__ protect works the same way.

## Separate folders for photos
The High-End cameras (_5d2_) have this option. One can change the folder where
the photos are saved.
See [DCF](http://en.wikipedia.org/wiki/Design_rule_for_Camera_File_system).

## Separate folder for 400plus stuff
It would be nice to have our files in separate folder. See the previous idea.

## Lens info
Continue investigation on lens info structures and tables.
This info can be useful for _Presets_ based on attached lens.

## PTP - Picture Transfer Protocol
Investigate on PTP stuff, the ultimate goal is to be able to upload the
_AUTOEXEC.BIN_ into the camera via the PTP (USB).
See [PTP](http://en.wikipedia.org/wiki/Picture_Transfer_Protocol).

## Help messages
Short help messages for every menu. Either as pop-up message
(__`StartTimer()`__ can be used), or with dedicated __HELP__ button.

---

# ROUTINES
## Useful routines
* `StartTimer(int time, void *proc, void *proc, int);`
  Canon uses this to schedule a proc for starting.
  In the both proc arguments they are giving the same pointer.
  Last arg is 0

## Routines which needs more attention
* `eventproc_SetCustomFunc`
* `eventproc_ExportToEventProcedure`
* `eventproc_CreateProxyOfEventProcedure`
* `eventproc_ShutDownAndRestartAfter`
* `eventproc_ShutDownAndRestartWhen`
* `eventproc_BlockUntilAfterTimeout`
* `PTPRspnd.StartTransportLog`
* `eventproc_SpecyficToPartnerEvent`
* `eventproc_ShowMemBlock`
* `eventproc_ResetMem`
* `eventproc_EnableBootDisk`
* `eventproc_DisableBootDisk`
* `eventproc_EnableDigitalGain`
* `eventproc_DisableDigitalGain`
* `eventproc_EnableLinearOffsetCorrect`
* `eventproc_DisableLinearOffsetCorrect`
* `eventproc_TransferNormalScreen` - normal
* `eventproc_TransferUpsideDownScreen` - upside-down
* `eventproc_TransferMirrorScreen` - mirror
* `eventproc_TransferRotateScreen` - rotate
* `PTP_Actions`
* `register_ptp_handler`


* `ChangeDprData (int what, int value);`
  2: red_eye
  3: beep
  4: auto_power_off
  5: view_type
  6: review_time
  7: auto_rotate
  8: lcd_brightness
  9: file_numbering
 10: language
 11: video_system
 12: ptp
 13: picture_style_mode
 14: histogram
 15: color_space
 16: forbid_rel
 17: iso
 18: metering
 19: selected_af_mode
 21: face_sensor_disable
 23: drive
 24: wb
 26: color_temp
 27: date_time
 28: cfmenupos
 29: cf_set_button_func
 30: cf_nr_for_long_exposure
 31: cf_efav_fix_x
 32: cf_afael_active_button
 33: cf_emit_aux
 34: cf_explevel_inc_third
 35: cf_mirror_up_lock
 36: cf_flash_metering
 37: cf_flash_sync_rear
 38: cf_qr_magnify
 39: field_188
 40: cf_emit_flash
 41: cf_extend_iso
 42: cf_aeb_sequence
 43: cf_si_indicate
 44: cf_menu_pos
 45: cf_fpsel_method
 46: cf_safety_shift
 47: cf_lens_button
 55: efcomp
 66: ae_bkt
 90: usb_connect_type
 91: menupos
113: play_jump_type
114: playback_file_id
115: playback_file_id_pos
138: field_18C
156: wb_bkt
157: wbcomp_gm
158: wbcomp_ab

vim: ft=markdown ts=4 sw=4 cc=80 spell:
