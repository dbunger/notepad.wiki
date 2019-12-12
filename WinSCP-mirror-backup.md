## First add to path

Assuming you are using Powershell...

```
$env:Path += "C:\Program Files (x86)\WinSCP"
```

## WinSCP synchronize

```
WinSCP.exe /log=winscp.out /command "open scp://daniel:<pwd>@raspberrypi" "synchronize remote test_sync test_sync -delete" "exit"
```

See https://winscp.net/eng/docs/scriptcommand_synchronize ...

## Watch the log

```
gc -Wait ..\winscp.out
```