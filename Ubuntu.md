## High cosntant CPU load of gvfs-udisks2-volume-monitor process

Disable monitoring of loopback devices and restart udev:

```
sudo tee /etc/udev/rules.d/90-loopback.rules <<EOF
# hide loopback devices from udisks
SUBSYSTEM=="block", DEVPATH=="/devices/virtual/block/loop*", ENV{UDISKS_PRESENTATION_HIDE}="1", ENV{UDISKS_IGNORE}="1"
EOF
sudo udevadm trigger --action=change
```

Resources
- https://github.com/k3s-io/k3s/issues/522#issuecomment-811737023
- https://askubuntu.com/questions/82470/what-is-the-correct-way-to-restart-udev

## xdg-desktop-portal-gnome taking too much RAM memory

This is memory not releasing bug, until it is fixed just restart it:

```
systemctl restart --user xdg-desktop-portal-gnome
```