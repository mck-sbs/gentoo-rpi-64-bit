Here are my own config files

`sshd_config` holds only `PasswordAuthentication yes`. Copy it to `/etc/ssh/sshd_config.d/00-password-authentication.conf` on the rpi before the first ssh login, or set the same line in `/etc/ssh/sshd_config`. See the "SSH login" section in the top level README.md.
