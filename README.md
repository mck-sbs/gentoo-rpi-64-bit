# Why gentoo (in my opinion)?
Gentoo is a great distro, if you want to have full access to all configuration capabilities. It has a very good package management system. It is also the perfect distro to learn linux. A major disadvantage of gentoo is the time it takes to compile packages. Imagine you visit a customer and need another browser on your laptop. You don't want to compile this package for half an hour. It is possible to install precompiled packages, but there are other distros which have better packages management systems for precompiled packages. An update of your system can also take several hours. The installation process on your PC / laptop is also very time consuming. But there are many people with gentoo installed on their productive systems and are happy with that. Once installed / configured, it is a very stable distro.

Raspberry Pi 4 with gentoo is the perfect combination to learn HW and SW. If your installation is broken, copy it to your SD card again. You can easily switch to other distros by replacing the sd card.

I've got a laptop with Ubuntu LTS to get my work done, which I also use to cross-compile the SW for the target (rpi).

# Setup and Real Time
-> see [wiki](https://github.com/mck-sbs/gentoo-rpi-64-bit/wiki).

## Corrections to wiki page "00 Build"

Follow the wiki page in order, but use the commands below at the
places noted. They replace the corresponding wiki commands.

### Pick the current stage3 tarball (wiki: "Get the sources")

Do not copy the dated file name from the wiki,
`stage3-arm64-desktop-openrc-20220227T233703Z.tar.xz`. Dated
autobuild tarballs are removed after a while, so that URL now
returns 404 and `wget` downloads nothing.

Open https://distfiles.gentoo.org/releases/arm64/autobuilds/current-stage3-arm64-desktop-openrc/
in a browser and take the newest `stage3-arm64-desktop-openrc-*.tar.xz`
file listed there. The same file name is in
`latest-stage3-arm64-desktop-openrc.txt` in that directory, so it
can be picked without browsing:

```
STAGE3_BASE=https://distfiles.gentoo.org/releases/arm64/autobuilds/current-stage3-arm64-desktop-openrc
STAGE3=$(curl -fsSL "$STAGE3_BASE/latest-stage3-arm64-desktop-openrc.txt" | awk '/^stage3-.*\.tar\.xz / {print $1; exit}')
echo "$STAGE3"
wget "$STAGE3_BASE/$STAGE3"
```

Check that `echo` prints a file name and that `wget` finishes
without a 404 before extracting. Use the downloaded name in place
of the dated name in the wiki extraction step:

```
sudo tar xpfv "$STAGE3" --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo/
```

### Install config.txt and cmdline.txt on the boot partition (wiki: "Configuration")

There is normally no `config.txt` on the boot partition at this
point: `firmware/boot` contains no `config.txt` (and no
`cmdline.txt`), so copying the firmware files does not create one.
Backing it up unconditionally fails with "cannot stat ...
No such file or directory". Back it up only if it exists:

```
if [ -f /mnt/gentoo/boot/config.txt ]; then
  sudo mv /mnt/gentoo/boot/config.txt /mnt/gentoo/boot/config_txt_bak
fi
```

Copy (do not move) `config.txt` and `cmdline.txt` to the boot
partition:

```
sudo cp -v config.txt /mnt/gentoo/boot/
sudo cp -v cmdline.txt /mnt/gentoo/boot/
```

`mv` reports "failed to preserve ownership ... Operation not
permitted" for these files because the boot partition (p1) is
FAT/vfat, which has no Unix ownership to preserve. `cp` does not
try to preserve ownership, so it works on that partition. The
local copies stay in the current directory after `cp` and can be
deleted with `rm` if wanted. Moving `fstab` and `inittab` to
`/mnt/gentoo/etc/` is unaffected: the root partition is ext4.

### Set the timezone (wiki: "Configuration")

`sudo echo "Europe/Berlin" > /mnt/gentoo/etc/timezone` fails with
"Permission denied" because the shell opens the redirection target
before `sudo` runs, so the file is opened as your normal user.
Let `tee` do the writing with root privileges instead:

```
echo "Europe/Berlin" | sudo tee /mnt/gentoo/etc/timezone >/dev/null
```
