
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
  $FILE=$DELIMITER.Trim() + $SPL[1]
  $CHECKSUM_COMPUTED=(Get-FileHash "$FILE").Hash
  #"$FILE has saved checksum $CHECKSUM and computed $CHECKSUM_COMPUTED"
  if ($CHECKSUM -ne $CHECKSUM_COMPUTED) {
    "Alaaaarm: $FILE has saved checksum $CHECKSUM and computed $CHECKSUM_COMPUTED"
  }
  $i=$i+1
  Write-Progress -Activity "Doing $CHECKSUMFILE" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
}
```