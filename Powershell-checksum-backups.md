
## Fetch current checksums

```
$DIR="U:\"
$NAME="Fotos_2009"

gci -Path "${DIR}" -Recurse -File | 
    Resolve-Path | %{
    $_ -replace ".*${DIR}\",""
  } | 
  Sort-Object |
  Out-File -Append "${NAME}.files"

$COUNTALL=(gc "${NAME}.files"|measure).Count; $i=0; gc "${NAME}.files" | %{
  $HASH=(Get-FileHash "${DIR}$_").Hash
  "$HASH $_" | Out-File -Append "${NAME}.sha256"
  $i=$i+1
  Write-Progress -Activity "Doing checksums for ${NAME}.files" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
}
ls 
```

## Verify existing backups
```
$CHECKSUMFILE=(gi "*sha256*").Name; $CHECKSUMFILE
$DELIMITER=" Fotos"
$COUNTALL=(gc "$CHECKSUMFILE"|measure).Count; $i=0; gc "$CHECKSUMFILE" | %{
  $SPL=("$_" -split "$DELIMITER")
  $CHECKSUM=$SPL[0]
  $FILE=$SPL[1]
  $FILE | Out-File -Append "checksum_2010.files"
  $RETRY_COUNT=1
  $CHECKSUM_COMPUTED=""
  while ((-not $CHECKSUM_COMPUTED) -and ($RETRY_COUNT -lt 10)) {
    $CHECKSUM_COMPUTED=(Get-FileHash "$REMOTE_DIR$FILE").Hash
    $RETRY_COUNT=$RETRY_COUNT+1
  }
  if ($CHECKSUM -ne $CHECKSUM_COMPUTED) {
    "Alaaaarm: $FILE has saved checksum $CHECKSUM and computed $CHECKSUM_COMPUTED"
    $_ | Out-File -Append "checksum_2010.error"
  } else {
    $FILE | Out-File -Append "checksum_2010.success"
  }
  $i=$i+1
  Write-Progress -Activity "Doing $CHECKSUMFILE" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
}
```