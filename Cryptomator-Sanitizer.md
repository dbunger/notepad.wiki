
# Download
* https://community.cryptomator.org/t/sanitizer-how-to-use/43
* https://github.com/cryptomator/sanitizer/releases
* https://jdk.java.net/13/

# Use
```
C:\Users\gewin\Downloads\openjdk-13.0.2_windows-x64_bin\jdk-13.0.2\bin\java.exe -jar C:\Users\gewin\Downloads\sanitizer-0.16.jar check -vault .\Cryptomator_GDrive -deep -output crSan2020-02-18_2
```
or
```
C:\Users\gewin\Downloads\openjdk-13.0.2_windows-x64_bin\jdk-13.0.2\bin\java.exe -jar C:\Users\gewin\Downloads\sanitizer-0.16.jar check -vault .\Cryptomator_GDrive -deep -output crSan2020-02-18_2 -solve MissingEqualsSign UppercasedFile LowercasedFile OrphanMFile FileSizeOfZeroInHeader NameNormalization FileSizeInHeader
```