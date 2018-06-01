## Generating passwords
'''
 head /dev/urandom | tr -dc A-Za-z0-9 | head -c 33 ;
'''
'''
date | md5sum
'''

## Using TOTP (timebased one time passwords)
* Google Authenticator
* [Duo](https://duo.com/)
** Supports Amazon, Google, Github ... it's easy with the noce QR code scanning ...