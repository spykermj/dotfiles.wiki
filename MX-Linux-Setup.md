# MX Linux 21 advanced hardware support setup for HP Envy x365 with AMD

## Partitioning

The initial install mostly works, but there are some annoyances. Do NOT initially encrypt the boot or root partition as the partition encryption tools use version 2 format of the LUKS headers for encryption. `Grub2` does not yet support this version. Boot partition encryption is probably something to always avoid, but I do hope to eventually work out how to encrypt the root partition with the LUKS version 1 headers so `Grub2` can work with it.

For future reference, the commands that were executed to set up `Grub2` and also how to set up the initramfs are as follows:

* `update-grub`
* `update-initramfs -u -t -k all`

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