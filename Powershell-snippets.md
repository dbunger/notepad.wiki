
# Powershell snippets

# Command History

```
cat (Get-PSReadlineOption).HistorySavePath | select -Last 200
```

# Hash

```
$hash=@{"hell"=0; "worl"="d"}
$hash["hell"]
$out.GetEnumerator() | sort -Property Name | Format-Table Name, @{Expression="Value"; FormatString="n0"}
```

# Check and Reconnect Wifi

```
while ($true) {
  if (Test-Connection -Count 4 -Quiet -Delay 3 www.heise.de) 
    { echo Yay }
  else {
    echo Noooooooooooooooooooooooooooooooooo
    Get-Date | Out-File -Append Reconnect_fritzbox.log
    netsh wlan disconnect; sleep 3;
    netsh wlan connect name=freiesWlanPark28;
  }
  Get-Date
  sleep 3
}
```

## where

```
gci | where Length -lt 2mb
```

## String formatting

```
'The result is {0:n0}' -f $l
```
[https://ss64.com/ps/syntax-f-operator.html](https://ss64.com/ps/syntax-f-operator.html)
```
'Hallo' -replace "l","1"
```

## Networking

```
netsh interface ipv4 show ipstats
netsh interface ipv4 show tcpconnections
```

```
NetStat
```

```
Get-Counter -Counter (Get-Counter -ListSet ipv4).paths
```

```
while ($true) {
  "==================================="
  Get-Date
  $received_before=$received
  $received=(Get-NetAdapterStatistics).ReceivedBytes
  $sent_before=$sent
  $sent=(Get-NetAdapterStatistics).SentBytes
  "ReceivedBytes:  {0:n}" -f $received
  "Received delta:      {0:n}" -f ($received - $received_before)
  "SentBytes:    {0:n}" -f $sent
  "Sent delta:         {0:n}" -f ($sent - $sent_before)
  sleep 10
}
```

## OutGridView

```
Get-Counter -ListSet * |
Sort-Object CounterSetName |
Select-Object CounterSetName |
Out-GridView
```
GUI box with filtering. Nice.