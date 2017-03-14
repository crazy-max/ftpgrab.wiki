`$ /etc/init.d/ftp-sync <CONFIG_FILE>`

**CONFIG_FILE** is a config file located in `/opt/ftp-sync/conf`.<br />
ex. `$ /etc/init.d/ftp-sync seedbox.conf`

### Automatic sync with cron

You can automatically synchronize FTP files by calling the script in a [crontab](http://en.wikipedia.org/wiki/Crontab).<br />
For example :

```
0 4 * * * cd /etc/init.d/ && ./ftp-sync seedbox.conf >/dev/null 2>&1
```

This will synchronize your FTP files using the config file `seedbox.conf` every day at 4 am.
