```
rsync -rvptnc 1/* 2
```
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