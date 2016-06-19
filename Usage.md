`$ /etc/init.d/ftp-sync <DIR_DEST>`

**DIR_DEST** is the directory where the files will be downloaded.<br />
ex. `$ /etc/init.d/ftp-sync /tmp/seedbox/`

### Automatic sync with cron

You can automatically synchronize FTP files by calling the script in a [crontab](http://en.wikipedia.org/wiki/Crontab).<br />
For example :

    0 4 * * * cd /etc/init.d/ && ./ftp-sync /tmp/seedbox/ >/dev/null 2>&1

This will synchronize your FTP files with the directory `/tmp/seedbox/` every day at 4 am.
