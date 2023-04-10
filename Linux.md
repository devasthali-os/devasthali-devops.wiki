Alpine Linux 
-----------

Part 1
---------

1. download the iso from here https://alpinelinux.org/downloads/
At this time, I am downloading https://fr.alpinelinux.org/alpine/v3.4/releases/x86/alpine-3.4.6-x86.iso

2. Create a VBox for alpine and attach the ISO
3. Change the VBox network adaptor so that there is internet in the VBox. I'm using `Bridge Adaptor`.
4. start the VBox and login as root user.
5. `setup-alipne` with the same command which will configure Keyboard layout, timezone, network config, boot config.
6. `apk updade` followed by by `setup-xorg-base`, `apk add xfce4`. (`setup-xorg-base` may need `rc-update add mdev sysinit`)

7. `rc-service dbus start`

Reference
----------

https://wiki.alpinelinux.org/wiki/XFCE_Setup

Part 2
---------

1. `apk add lxmd` followed by `rc-service lxdm start` 
or `startxfce4`

2. a dark screen pops up, looks like GUI

Ref
----

https://wiki.alpinelinux.org/wiki/Gnome_Setup
