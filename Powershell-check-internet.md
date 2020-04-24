
Checks the internet connection.
If failing verifies the connection to the local gateway (fritz.box).

```
if (Test-Connection -Count 4 -Quiet -Delay 3 www.heise.de) { echo Yay }
else {
  echo Noooooooooooooooooooooooooooooooooo
  Get-Date | Out-File -Append Reconnect_fritzbox.log
  netsh wlan disconnect; sleep 3;
  netsh wlan connect name=Drahtlos23;
}
Get-Date
sleep 3
}
```

```
ping -t www.heise.de
```

```
function log($msg){
"{0:s}: {1:s}" -f (Get-Date).DateTime, $msg | Out-File -Append check_internet.log
}
while ($true) {
  Test-Connection -Count 1 8.8.8.8
  if ( -not $? ) {
    log("error to 8.8.8.8")
    log($Error[0])
    log("Checking fritz.box")
    Test-Connection -Count 1 fritz.box
    if ( -not $? ) {
      log("error to fritz.box")
      log($Error[0])
    } else {
      log("fritz.box is working, but 8.8.8.8 not")
    }
  }
  sleep 3
}
```