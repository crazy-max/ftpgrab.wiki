Before installing FTP Sync, check the [[Requirements]], then execute the following commands to download the script :

```console
$ mkdir -p /opt/ftp-sync/conf /var/log/ftp-sync
$ wget https://raw.github.com/crazy-max/ftp-sync/master/ftp-sync.sh -O /etc/init.d/ftp-sync --no-check-certificate
$ chmod +x /etc/init.d/ftp-sync
$ wget https://raw.github.com/crazy-max/ftp-sync/master/ftp-sync.conf -O /opt/ftp-sync/ftp-sync.conf --no-check-certificate
```

FTP Sync can be run multiple times depending on the number of config files.<br />
More info on the [[Configuration]] page.
