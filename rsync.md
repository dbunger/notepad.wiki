
Option 'a' includes 'lDp' which doesn't work for 1u1 Onlinespeicher.

```
rsync -rvtgocn 1/* 2
rsync -rvtgocn --delete --progress --stats 1/* 2
```
###
```
rsync -anc --stats 1/* 2
rsync -ac --progress 1/* 2
rsync -ac --info=all2 1/* 2
rsync -ac --progress --stats --delete --no-D 1/* 2
rsync -rciv --progress --stats --delete --log-file=/tmp/rlog 1/* 2
```
* -a                      equals -rlptgoD (recursive,links,perms,modtimes,group,owner,devices+specials)
* -r, --recursive             recurse into directories
* --list-only             list the files instead of copying them
* --progress 
* --size-only             skip files that match in size
* -c, --checksum              skip based on checksum, not mod-time & size
* --delete                delete extraneous files from destination dirs; works not for files in the root directory (of the rsync file item list)

Equivalent to ```Robocopy /MIR``` => ```rsync -r --delete```
Robocopy source is a (parent) directory, but a "item list" in rsync. Therefor ```Robocopy 1 2``` is ```rsync 1/* 2``` in rsync.

* -t, --times                 preserve modification times
* -p, --perms                 preserve permissions
* --info=all2                 or 'progress,flist0,...'
* --stats       
* --log-file=/tmp/rlog
* --bwlimit                   limit bandwidth, --bwlimit=0 unlimited, --bwlimit=1.5m 1.5MByte
* --outbuf=N|L|B              set out buffering to None, Line, or Block