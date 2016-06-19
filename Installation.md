Before installing ftp-sync, check the [Requirements](../../wiki/Requirements), then execute the following commands to download the script :
```console
$ mkdir -p /etc/ftp-sync/ /var/log/ftp-sync/
$ wget https://raw.github.com/crazy-max/ftp-sync/master/ftp-sync.sh -O /etc/init.d/ftp-sync --no-check-certificate
$ chmod +x /etc/init.d/ftp-sync
$ wget https://raw.github.com/crazy-max/ftp-sync/master/ftp-sync.conf -O /etc/ftp-sync/ftp-sync.conf --no-check-certificate
```

If you change the location of the config file, do not forget to change the path in the ftp-sync script file for the CONFIG_FILE var (default `/etc/ftp-sync/ftp-sync.conf`).
