# Why gentoo (in my opinion)?
Gentoo is a great distro, if you want to have full access to all configuration capabilities. It has a very good package management system. It is also the perfect distro to learn linux. A major disadvantage of gentoo is the time it takes to compile packages. Imagine you visit a customer and need another browser on your laptop. You don't want to compile this package for half an hour. It is possible to install precompiled packages, but there are other distros which have better packages management systems for precompiled packages. An update of your system can also take several hours. The installation process on your PC / laptop is also very time consuming. But there are many people with gentoo installed on their productive systems and are happy with that. Once installed / configured, it is a very stable distro.

Raspberry Pi 4 with gentoo is the perfect combination to learn HW and SW. If your installation is broken, copy it to your SD card again. You can easily switch to other distros by replacing the sd card.

I've got a laptop with Ubuntu LTS to get my work done, which I also use to cross-compile the SW for the target (rpi).

# Setup and Real Time
-> see [wiki](https://github.com/mck-sbs/gentoo-rpi-64-bit/wiki).

# SSH login: enable password authentication first
The default Gentoo `/etc/ssh/sshd_config` has `PasswordAuthentication no`. On current Gentoo the same setting is in `/etc/ssh/sshd_config.d/9999999gentoo-pam.conf`. With that default a first login with a password is refused and `ssh` only reports `Permission denied (publickey)`. The server offers publickey login only in that case, so this error does not mean a client key is broken.

Before the first `ssh` login (wiki page "03 ssh"), enable password login on the rpi, for example with `nano /etc/ssh/sshd_config` and the line `PasswordAuthentication yes`. On current Gentoo, copy [my_configs/sshd_config](my_configs/sshd_config) to `/etc/ssh/sshd_config.d/00-password-authentication.conf` instead, so the setting is read before `9999999gentoo-pam.conf`. Do not replace the whole `/etc/ssh/sshd_config` with that file; it holds only this one setting.

Then restart sshd and check the effective setting with `sshd -T | grep -i passwordauthentication` (it must print `passwordauthentication yes`) before you try to log in from another host.

Once login with an ssh key works (for example after `ssh-copy-id`), set `PasswordAuthentication` back to `no` again.
