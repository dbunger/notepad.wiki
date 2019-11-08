Set registry key 
```
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\MRxDAV\Parameters
DWORD: FsCtlRequestTimeoutInSec
```
to 86400...

Win+R => 'regedit'

See [here](https://blogs.technet.microsoft.com/netro/2012/01/21/upload-of-large-files-100-mb-via-webdav-on-windows-7-is-failing-when-upload-takes-longer-than-30-minutes/).