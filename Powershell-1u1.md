
# Upload+Check Foto backup on 1und1

```
$YEAR=2014
```

## Fetch filelists

```
gci -Path "D:\Daniel\MirrorTo1u1\Fotos_${YEAR}_1u1_on_Aspire" -Recurse -File |
  Resolve-Path | %{
    $_ -replace ".*Fotos_${YEAR}_1u1_on_Aspire\\",""
  } |
  Sort-Object |
  Out-File Fotos_${YEAR}_1u1_on_Aspire.files
```

## Same for remote 1u1

```
gci -Path "Y:\Fotos_${YEAR}_1u1" -Recurse -File |
Resolve-Path | %{
  $_ -replace ".*Fotos_${YEAR}_1u1\\",""
  } |
Sort-Object |
Out-File Fotos_${YEAR}_1u1.files
```

## Find the diff

```
(compare (gc Fotos_${YEAR}_1u1_on_Aspire.files) (gc Fotos_${YEAR}_1u1.files) | ?{$_.SideIndicator -eq '<='}).InputObject | Out-File Fotos_${YEAR}_1u1.upload
```

## Copy

```
$i=0;
gc C:\Users\gewin\Fotos_${YEAR}_1u1.upload | %{
  cp -Verbose "$_" "Y:\Fotos_${YEAR}_1u1\$_"
  $i=(($i+1))
  echo $i
}
```

## Checksum local

```
gci -Recurse -File -Path "D:\Daniel\MirrorTo1u1\Fotos_${YEAR}_1u1_on_Aspire\" | 
Get-FileHash | 
%{
  $_.Hash + " " + ($_.Path -replace ".*Fotos_${YEAR}_1u1_on_Aspire\\","")
  } | 
Sort-Object | 
Out-File -Append Fotos_${YEAR}_1u1_on_Aspire.sha256
```

## Checksum remote

```
gci -Recurse -File -Path "Y:\Fotos_${YEAR}_1u1\" | 
Get-FileHash | 
%{
  $_.Hash + " " + ($_.Path -replace ".*Fotos_${YEAR}_1u1\\","")
 } |
Sort-Object | 
Out-File -Append C:\Users\gewin\Fotos_${YEAR}_1u1.sha256
```

## Find delta

```
(compare (gc Fotos_${YEAR}_1u1_on_Aspire.sha256) (gc Fotos_${YEAR}_1u1.sha256)).InputObject -replace ".* ",""
```