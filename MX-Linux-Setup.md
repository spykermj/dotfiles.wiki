# MX Linux 21 advanced hardware support setup for HP Envy x365 with AMD

## Partitioning

The initial install mostly works, but there are some annoyances. Do NOT encrypt the boot partition as the partition encryption tools use version 2 format of the LUKS headers for encryption. `Grub2` does not yet support this version.

It is possible to configure encryption for all disks aside from boot. For now, I'm happy with this, but should I change my mind and look to set up encryption on the boot partition, this [page](https://cryptsetup-team.pages.debian.net/cryptsetup/encrypted-boot.html) seems promising.

## Natural scrolling

* `sudo apt remove --purge xserver-xorg-input-synaptics xserver-xorg-input-evdev`
* `sudo rm /etc/X11/xorg.conf.d/10-evdev.conf /etc/X11/xorg.conf.d/20-synaptics.conf`

Edit `/usr/share/X11/xorg.conf.d/40-libinput.conf` to have `Option "NaturalScrolling" "True"` for all pointer input types.

## Tap to click

Edit `/usr/share/X11/xorg.conf.d/40-libinput.conf` to have `Option "Tapping" "on"` for the touchpad.

## i3 install

* `sudo apt update`
* `sudo apt install i3`

### Key repeat for better `vim` experience

Add a line like this to the i3 configuration `.config/i3/config`:

```
exec --no-startup-id /usr/bin/xset r rate 200 100
```

### Swap Ctrl and CapsLock

Another line in `.config/i3/config`:

```
exec --no-startup-id /usr/bin/setxkbmap -option "ctrl:swapcaps"
```