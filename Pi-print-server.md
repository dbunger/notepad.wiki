
## Housekeeping

```
sudo apt-get update
sudo apt-get upgrade
```

## CUPS

https://pimylifeup.com/raspberry-pi-print-server/

```
sudo apt-get install cups
sudo usermod -a -G lpadmin pi
sudo cupsctl --remote-any
sudo /etc/init.d/cups restart
```

=> http://raspberrypi:631

## Samba

```
sudo apt-get install samba
sudo vi /etc/samba/smb.conf
# CUPS printing.  
[printers]
comment = All Printers
browseable = no
path = /var/spool/samba
printable = yes
guest ok = yes
read only = yes
create mask = 0700

# Windows clients look for this share name as a source of downloadable
# printer drivers
[print$]
comment = Printer Drivers
path = /var/lib/samba/printers
browseable = yes
read only = no
guest ok = no

sudo smbpasswd -a daniel

sudo /etc/init.d/smbd restart or
sudo reboot

```

In case you accidentally enabled password for pi =>

```
sudo smbpasswd -a pi
sudo smbpasswd -d pi
```