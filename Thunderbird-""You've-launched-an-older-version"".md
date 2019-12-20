When I upgraded my Thunderbird from 32 to 64bit I got an error at starting "You are starting with an older version". 

## First: Make the profile start-able again 

Most probably because of an add-on whose button I added to a menubar. Only assumption ...

Solution/Fix:

Start with

```
thunderbird.exe -P --allow-downgrade
```

Thanks to http://kb.mozillazine.org/Command_line_arguments_%28Thunderbird%29

## Update to latest

While I was able to start with that profile again, I was not on Thunderbird latest anymore. When triggering an update via Help/About it says "Update failed. Please download".

Solution:

Disable the plugin. Restart. Update Thunderbird. Restart. Probably the plugin got disabled. Then search for plugin updates or leave it disabled...

Note: Maybe it is rather specific to the update 68.3.0 to 68.3.1 and not so much about 32 to 64bit ... But I don't know for sure ...