
https://github.com/OpenMediaVault-Plugin-Developers/docs/blob/master/Adden-B-Installing_OMV5_on_an%20R-PI.pdf

## Install Raspbian Lite

* https://www.raspberrypi.org/downloads/raspbian/
* https://www.balena.io/etcher/

## Connect to Wifi

Unsecure network => /boot/wpa_supplicant.conf (will be copied to /etc next boot time and disappears from /boot, don't wonder ...)

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
country=DE
network={
    ssid="fr..28"
    key_mgmt=NONE
}
```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE
network={
    ssid="D...3"
    psk="w...n"
    key_mgmt=WPA-PSK
    pairwise=CCMP
    group=CCMP
}
```

* https://raspberrypi.stackexchange.com/questions/10251/prepare-sd-card-for-wifi-on-headless-pi
* https://www.raspberrypi.org/blog/another-update-raspbian/
* https://howchoo.com/g/ndy1zte2yjn/how-to-set-up-wifi-on-your-raspberry-pi-without-ethernet

## Enable ssh

Put an empty file on the /boot partition.

## SSH

```
ssh pi@raspberrypi
passwd
sudo adduser pi ssh
```

## Install OMV

```
wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
sudo reboot
```

## OMV gui

http://raspberrypi/

## Add exfat

```
sudo apt-get install exfat-fuse
```