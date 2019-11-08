
# Upload+Check Foto backup on 1und1

## Fetch filelists

```
gci -Path "D:\Daniel\MirrorTo1u1\Fotos_2014_1u1_on_Aspire" -Recurse -File |
  Resolve-Path | %{
    $_ -replace ".*Fotos_2014_1u1_on_Aspire\\",""
  } |
  Sort-Object |
  Out-File Fotos_2014_1u1_on_Aspire.files
```

## Same for remote 1u1

```
gci -Path "Y:\Fotos_2014_1u1" -Recurse -File |
Resolve-Path | %{
  $_ -replace ".*Fotos_2014_1u1\\",""
  } |
Sort-Object |
Out-File Fotos_2014_1u1.files
```

## Find the diff

```
(compare (gc Fotos_2014_1u1_on_Aspire.files) (gc Fotos_2014_1u1.files) | ?{$_.SideIndicator -eq '<='}).InputObject | Out-File Fotos_2014_1u1.upload
```

## Copy

```
$i=0;
gc C:\Users\gewin\Fotos_2014_1u1.upload | %{
  cp -Verbose "$_" "Y:\Fotos_2014_1u1\$_"
  $i=(($i+1))
  echo $i
}
```

## Checksum local

```
gci -Recurse -File -Path "D:\Daniel\MirrorTo1u1\Fotos_2014_1u1_on_Aspire\" | 
Get-FileHash | 
%{
  $_.Hash + " " + ($_.Path -replace ".*Fotos_2014_1u1_on_Aspire\\","")
  } | 
Sort-Object | 
Out-File -Append Fotos_2014_1u1_on_Aspire.sha256
```

## Checksum remote

```
gci -Recurse -File -Path "Y:\Fotos_2014_1u1\" | 
Get-FileHash | 
%{
  $_.Hash + " " + ($_.Path -replace ".*Fotos_2014_1u1\\","")
 } |
Sort-Object | 
Out-File -Append C:\Users\gewin\Fotos_2014_1u1.sha256
```

## Find delta

```
(compare (gc Fotos_2014_1u1_on_Aspire.sha256) (gc Fotos_2014_1u1.sha256)).InputObject -replace ".* ",""
```