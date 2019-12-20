When I upgraded my Thunderbird from 32 to 64bit I got an error at starting "You are starting with an older version". 

Most probably because of an add-on whose button I added to a menubar. Only assumption ...

Solution/Fix:

Start with

```
thunderbird.exe -P --allow-downgrade
```

Thanks to http://kb.mozillazine.org/Command_line_arguments_%28Thunderbird%29