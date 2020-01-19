
# Upload+Check Foto backup on 1und1

```
$YEAR="2014"
$LOCAL_SOURCE_DIR="D:\Daniel\MirrorTo1u1"
$REMOTE_TARGET_DIR="Y:"
```

## Mirror already uploaded remote

### Fetch remote directories
```
gci -Path "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1" -Recurse -Directory | 
    Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1\\",""
  } | 
  Sort-Object | 
  Out-File Fotos_${YEAR}_1u1.directories
```

### mirror them to local
```
gc Fotos_${YEAR}_1u1.directories | %{
  New-Item -Verbose -Type Directory "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_"
}
```

### Fetch small remote files including security keys
```
gci -Path "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1" -Recurse -File | 
    where Length -lt 1mb | 
    Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1\\",""
  } | 
  Sort-Object | 
  Out-File Fotos_${YEAR}_1u1.files.below1mb
```
```
$COUNTALL=(gc "Fotos_${YEAR}_1u1.files.below1mb"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1.files.below1mb | %{
  Get-Date
  cp -Verbose "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_" "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_"
  if ( -not $? ) {
    echo $_ | Out-File -Append Fotos_${YEAR}_1u1.downloaderror
  }
  $i=$i+1
  Write-Progress -Activity "Download encrypted files below 1mb" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```
* Mount locally and copy all files
* Unmount

### Check max 3k files per folder

```
gci -Path "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire" -Recurse -Directory |
  Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1_on_Aspire\\",""
  } |
  sort | %{
    $c=(gci -Depth 1 -Path "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_" -File | measure).count
    if ($c -gt 2999) {
      echo ">>Alaaaarm: 1u1 max 3K Files pro Ordner: "$_" ("$c")<<<<"
    }
  }
```

### Fetch local directories including possible new ones
```
gci -Path "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire" -Recurse -Directory |
  Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1_on_Aspire\\",""
  } |
  Sort-Object |
  Out-File -Append Fotos_${YEAR}_1u1_on_Aspire.directories
```
  
### create possible new directories remote
```
gc Fotos_${YEAR}_1u1_on_Aspire.directories | %{
  New-Item -Verbose -Type Directory "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_"
}
```

## Fetch filelists

```
gci -Path "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire" -Recurse -File |
  Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1_on_Aspire\\",""
  } |
  Sort-Object |
  Out-File Fotos_${YEAR}_1u1_on_Aspire.files
```

## Same for remote 1u1

```
gci -Path "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1" -Recurse -File |
Resolve-Path | %{
  $_ -replace ".*Fotos_${YEAR}_1u1\\",""
  } |
Sort-Object |
Out-File Fotos_${YEAR}_1u1.files
```

## Find the diff

```
(compare (gc Fotos_${YEAR}_1u1_on_Aspire.files) (gc Fotos_${YEAR}_1u1.files)).InputObject | Out-File Fotos_${YEAR}_1u1.diff
```

## Paranoic delete all files on remote which are not on local

```
$COUNTALL=(gc "Fotos_${YEAR}_1u1.diff"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1.diff| %{
  Get-Date
  rm -Verbose "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_"
  $i=$i+1
  Write-Progress -Activity "Delete diff files" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```

## Verify checksum for all local files

```
$COUNTALL=(gc "Fotos_${YEAR}_1u1_on_Aspire.files"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1_on_Aspire.files | %{
  Get-Date
  $_
  $SOURCE_HASH=(Get-FileHash "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_").Hash
  $SOURCE_HASH
  $TARGET_HASH=(Get-FileHash "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_").Hash
  $TARGET_HASH
  if ($SOURCE_HASH -ne $TARGET_HASH) {
    $_ | Out-File -Append Fotos_${YEAR}_1u1.checksumerror
  }
  $i=$i+1
  Write-Progress -Activity "Verify checksums" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```

## Prepare for iteration
```
mv Fotos_${YEAR}_1u1.checksumerror Fotos_${YEAR}_1u1.upload
```

## Iterate Copy-Check-Repeat

### Copy
```
$COUNTALL=(gc "Fotos_${YEAR}_1u1.upload"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1.upload | %{
  Get-Date
  (gi "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_").Length
  cp -Verbose "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_" "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_"
  if ( -not $? ) {
    echo $_ | Out-File -Append Fotos_${YEAR}_1u1.uploaderror
  }
  $i=$i+1
  Write-Progress -Activity "Upload files" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```

### Verify

```
$COUNTALL=(gc "Fotos_${YEAR}_1u1.upload"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1.upload | %{
  Get-Date
  $_
  $SOURCE_HASH=(Get-FileHash "${LOCAL_SOURCE_DIR}\Fotos_${YEAR}_1u1_on_Aspire\$_").Hash
  $SOURCE_HASH
  $TARGET_HASH=(Get-FileHash "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_").Hash
  $TARGET_HASH
  if ($SOURCE_HASH -ne $TARGET_HASH) {
    $_ | Out-File -Append Fotos_${YEAR}_1u1.checksumerror
  }
  $i=$i+1
  Write-Progress -Activity "Verify checksums" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```

### Prepare next iteration

Delete paranoic any "partial" uploaded files to not have conflicts with a second upload/try.
```
$COUNTALL=(gc "Fotos_${YEAR}_1u1.checksumerror"|measure).Count; $i=0; gc Fotos_${YEAR}_1u1.checksumerror | %{
  Get-Date
  rm -Verbose "${REMOTE_TARGET_DIR}\Fotos_${YEAR}_1u1\$_"
  $i=$i+1
  Write-Progress -Activity "Delete all files with checksum errors" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
  $i
}
```
Cycle files...
```
rm Fotos_${YEAR}_1u1.upload*
mv Fotos_${YEAR}_1u1.checksumerror Fotos_${YEAR}_1u1.upload
```

