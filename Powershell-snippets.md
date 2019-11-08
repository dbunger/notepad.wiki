
# Powershell snippets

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