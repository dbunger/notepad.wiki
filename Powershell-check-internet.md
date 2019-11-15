
Checks the internet connection.
If failing verifies the connection to the local gateway (fritz.box).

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