Set registry key 
```
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\MRxDAV\Parameters
DWORD: FsCtlRequestTimeoutInSec
```
to 86400...

Win+R => 'regedit'

See [here](https://blogs.technet.microsoft.com/netro/2012/01/21/upload-of-large-files-100-mb-via-webdav-on-windows-7-is-failing-when-upload-takes-longer-than-30-minutes/).

-----------------------------------

(Update, 2020-01-15)

After upgrading to 1909, it stopped working. The 30m timeout was effective again. In the registry I found 2 new keys set to 1800s. After changing them to 86400, it works as before ...

* CreateRequestTimeoutInSeconds
* CloseRequestTimeoutInSeconds