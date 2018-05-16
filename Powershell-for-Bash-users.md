## Powershell for Linux users

file by line
```bash
while read line; do echo $line; done < C:\Users\daniel\tmp\test.sed
```
 => 
```powershell
Get-Content C:\Users\daniel\tmp\test.sed | ForEach { $_ }
```

Grep+Sed
```bash
grep "Broken" .\cryptomator.log | sed "s/.*\\\\sd2dav/\\\\sd2dav/g" 
```
 => 
```powershell
Select-String "Broken" .\cryptomator.log | %{$_ -replace ".*\\\\sd2dav","\\\\sd2dav"} > C:\Users\daniel\tmp\test.sed
```

Find simple
```bash
find ./Fotos_2016
```
 => 
```powershell
Get-ChildItem -Recurse -Name -Path .\Fotos_2016
```

Find files
```bash
find ./Fotos -type f
```
 => 
```powershell
Get-ChildItem -Recurse -Name -File -Path .\Fotos_2016
 => -Depth
 => -Directory
```

by size
```bash
find . -size -400m
```
 => ??? somehow -lt isn't working
```
by size #2 
```bash
find . -size +400m
```
 => 
```powershell
Get-ChildItem -Path "Fotos_2016" -Recurse -File | where Length -gt 400mb | Resolve-Path | %{$_ -replace ".*Fotos_2016","Fotos_2016"}
 => (Get-ChildItem -Path "Fotos_2016" -Recurse -File | where Length -gt 400mb).FullName
```

Grep 
```bash
grep hello welt.txt
```
 => 
```powershell
Select-String "hello" welt.txt
 => Select-String -Path welt.txt -Pattern "hello"
 => -NotMatch
 => Select-String -Pattern "hello" welt.txt
  => "hello" > welt.txt
```
 
pipe out
 => 
```powershell
 | Out-File c:\temp\output.txt
```

Head 
```bash
head -10
```
 => 
```powershell
Get-Content -TotalCount 10 log.txt
 => Get-Content log.txt | select -first 10
 => Get-Content -Tail 1 .\out.txt
```

Sort
```bash
sort out.txt
```
 => 
```powershell
Get-Content out.txt | Sort-Object
 => -Descending, -Unique
```
 
compare by line
 => 
```powershell
diff (gc out.txt) (gc out2.txt) -PassThru
 => Compare-Object -ReferenceObject (Get-Content .\out.txt) -DifferenceObject (Get-Content .\out2.txt)
 => diff (gc out.txt) (gc out2.txt)
```

Count
```bash
wc -l
```
 => 
```powershell
gc out.txt | measure
 => Get-Content out.txt | Measure-Object
 => cat out.txt, type out.txt
```
 
split file
 https://gallery.technet.microsoft.com/scriptcenter/PowerShell-Split-large-log-6f2c4da0
 https://discoposse.com/2011/09/29/powershell-splitting-log-files/