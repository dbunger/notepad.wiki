
Example on how to slit and join strings and how to do a progress bar/indicator

```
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
  Write-Progress -Activity "Search in Progress" -Status "$i of $COUNTALL completed" -PercentComplete ($i*100/$COUNTALL);
}
```