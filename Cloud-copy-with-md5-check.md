## Fix broken Cryptomator files
* [Cryptomator Sanitizer](https://github.com/cryptomator/sanitizer)
```powershell
java -jar .\sanitizer-0.15.jar check -vault U:\Cryptomator_1und1\
java -jar .\sanitizer-0.15.jar check -vault U:\Cryptomator_1und1\ -output Cryptomator_1und1_2018-06-17 -solve MissingEqualsSign,UppercasedFile,LowercasedFile,OrphanMFile,FileSizeOfZeroInHeader,FileSizeInHeader,NameNormalization
```

## With Powershell
First fetch files <=20mb, >20mb (try later), all and all directories
```powershell
Get-ChildItem -Path "Fotos_2011" -Recurse -File | where Length -le 20mb | Resolve-Path | %{$_ -replace ".*Fotos_2011","Fotos_2011"} | Sort-Object | Out-File Fotos_2011.files.upto20mb
Get-ChildItem -Path "Fotos_2011" -Recurse -File | where Length -gt 20mb | Resolve-Path | %{$_ -replace ".*Fotos_2011","Fotos_2011"} | Sort-Object | Out-File Fotos_2011.files.bigger20mb
Get-ChildItem -Path "Fotos_2011" -Recurse -File | Resolve-Path | %{$_ -replace ".*Fotos_2011","Fotos_2011"} | Sort-Object | Out-File Fotos_2011.files
Get-ChildItem -Path "Fotos_2011" -Recurse -Directory | Resolve-Path | %{$_ -replace ".*Fotos_2011","Fotos_2011"} | Sort-Object | Out-File Fotos_2011.directories
```
wc -l 
```powershell
Get-Content Fotos_2011.directories | Measure-Object
```
Create directories first
```powershell
$i=1; Get-Content Fotos_2011.directories | ForEach-Object { Write-Output "$_ ($i von 69)" ; $i+=1 ; New-Item -Type Directory -WhatIf "X:\$_" }
```
Now copy and check sha256, log errors to file
```powershell
$i=1; Get-Content Fotos_2011.files.upto20mb | ForEach-Object { $date=Get-Date; Write-Output "$(date): $_ ($i von 7932)" ; $i+=1 ; $SOURCE_HASH=(Get-FileHash "Y:\$_").hash; Write-Output $SOURCE_HASH; Copy-Item "Y:\$_" "X:\$_" ; $TARGET_HASH=(Get-FileHash "X:\$_").hash; Write-Output $TARGET_HASH; if ( $SOURCE_HASH -ne $TARGET_HASH ) { Write-Output "$_" | Out-File -Append Fotos_2011.error } }
```
Same as above multi-line
```powershell
$i=1; Get-Content Fotos_2011.files.upto20mb | 
ForEach-Object { 
  Write-Output "$_ ($i von 7932)" ; 
  $i+=1 ; 
  $SOURCE_HASH=(Get-FileHash "Y:\$_").hash; 
  Write-Output $SOURCE_HASH; 
  Copy-Item "Y:\$_" "X:\$_" ; 
  $TARGET_HASH=(Get-FileHash "X:\$_").hash; 
  Write-Output $TARGET_HASH; 
  if ( $SOURCE_HASH -ne $TARGET_HASH ) { 
Write-Output "$_" | 
Out-File -Append Fotos_2011.error 
  } 
}
```

## Create directory structure
```bash
find ./Fotos_2000-2005 -type d > directories.all
while read line; do echo $line; mkdir -pv /cygdrive/z/"$line"; done < directories.all
```
## Fetch all files as todo
```bash
find ./Fotos_2000-2005 -type f | sort > files.all
```
## Start first round
```bash
i=1; while read line; do echo "$line ($i von 601)"; cp -uvf "$line" /cygdrive/z/"$line" && echo $line >> Fotos_2000-2005.copied; i=$((i+1)); done < files.all
```

## First check 
(in target folder)
```bash
i=1; while read line; do echo "$line ($i von 601)"; md5sum "$line" >> Fotos_2000-2005_unsorted.md5 && echo $line >> Fotos_2000-2005.md5.processed; i=$((i+1)); done < /cygdrive/x/Transfer_Fotos_1u1/files.all
sort Fotos_2000-2005_unsorted.md5 > Fotos_2000-2005.md5
```
Do the same in the source folder ... and then compare
```bash
comm -3 Fotos_2000-2005.md5 /cygdrive/z/Fotos_2000-2005.md5 | sed "s/.*Fotos_2000-2005/Fotos_2000-2005/g" > Fotos_2000-2005.retry
```
... solange bis (wc -l == 0)
first delete any partial copied files
```bash
i=1; while read line; do echo "$line ($i von 35)"; rm -vf "$line"; i=$((i+1)); done < /cygdrive/x/Transfer_Fotos_1u1/Fotos_2000-2005.retry
i=1; while read line; do echo "$line ($i von 601)"; cp -uvf "$line" /cygdrive/z/"$line" && echo $line >> Fotos_2000-2005.retry.copied; i=$((i+1)); done < Fotos_2000-2005.retry
i=1; while read line; do echo "$line ($i von 601)"; md5sum "$line" >> Fotos_2000-2005.retry.md5.unsorted && echo $line >> Fotos_2000-2005.retry.md5.processed; i=$((i+1)); done < /cygdrive/x/Transfer_Fotos_1u1/Fotos_2000-2005.retry
sort Fotos_2000-2005.retry.md5.unsorted > Fotos_2000-2005.retry.md5
comm -3 Fotos_2000-2005.retry.md5 /cygdrive/z/Fotos_2000-2005.retry.md5 | sed "s/.*Fotos_2000-2005/Fotos_2000-2005/g" > Fotos_2000-2005.retry.2
```

## Where is the Cryptomator logfile? Fix broken directory file
* https://community.cryptomator.org/t/where-is-the-log-file-located/24
* The problem is a corrupt file system within the Cryptomator files. You get an "I/O error" or "Permission denied". You must delete the files on the WebDAV layer. Just do an access on all files within the Cryptomator filesystem and check the log for errors "Broken directory file" ...
```
    Windows: %appdata%/Cryptomator/cryptomator.log
    OS X: ~/Library/Logs/Cryptomator/cryptomator.log
    Linux: ~/.Cryptomator/cryptomator.log
```
```
cryptomator.log:23:17:49:15.794 [Server thread 005] WARN  o.c.cryptofs.CryptoDirectoryStream - Broken directory file \\
sd2dav.1und1.de@SSL\DavWWWRoot\Cryptomator_1und1\d\7G\HWCLTUFC...GYXA====. Exception: Failed to load contents of directory file at path \\sd2dav.1und1.de@SSL\DavWWWRoot\
Cryptomator_1und1\d\7G\HWCL...GYXA====
```
```powershell
Select-String "Broken" .\cryptomator.log | %{$_ -replace ".*\\\\sd2dav","\\\\sd2dav"} > C:\Users\daniel\tmp\broken.files
Get-Content C:\Users\daniel\tmp\test.sed | ForEach { Remove-Item $_ }
```

## Do the same with Boxcryptor
* https://www.boxcryptor.com/de/help/faq-and-troubleshooting/windows/#how-to-create-a-debug-log
```
Win+R && bc.cmd
debug
=> log file on the desktop
debug --set-debug-mode=FALSE
```