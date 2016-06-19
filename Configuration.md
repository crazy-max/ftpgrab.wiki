Before running the script, you must change some vars in the config file `/etc/ftp-sync/ftp-sync.conf` :

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Misc](#misc)
  - [LOGS\_DIR](#logs%5C_dir)
  - [PID\_FILE](#pid%5C_file)
  - [EMAIL\_LOG](#email%5C_log)
  - [DEBUG](#debug)
- [FTP](#ftp)
  - [FTP\_HOST](#ftp%5C_host)
  - [FTP\_PORT](#ftp%5C_port)
  - [FTP\_USER](#ftp%5C_user)
  - [FTP\_PASSWORD](#ftp%5C_password)
  - [FTP\_SOURCES](#ftp%5C_sources)
- [FTP security](#ftp-security)
  - [FTP\_SECURE](#ftp%5C_secure)
  - [FTP\_CHECK\_CERT](#ftp%5C_check%5C_cert)
- [Download](#download)
  - [DL\_METHOD](#dl%5C_method)
  - [DL\_USER](#dl%5C_user)
  - [DL\_GROUP](#dl%5C_group)
  - [DL\_CHMOD](#dl%5C_chmod)
  - [DL\_REGEX](#dl%5C_regex)
  - [DL\_RETRY](#dl%5C_retry)
  - [DL\_RESUME](#dl%5C_resume)
  - [DL\_HIDE\_SKIPPED](#dl%5C_hide%5C_skipped)
  - [DL\_HIDE\_PROGRESS](#dl%5C_hide%5C_progress)
  - [DL\_CREATE\_BASEDIR](#dl%5C_create%5C_basedir)
- [Hash](#hash)
  - [HASH\_ENABLED](#hash%5C_enabled)
  - [HASH\_TYPE](#hash%5C_type)
  - [HASH\_STORAGE](#hash%5C_storage)
  - [HASH\_DIR](#hash%5C_dir)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Misc

### LOGS\_DIR

* **required**
* default value `/var/log/ftp-sync`

Path to save ftp-sync logs.<br />
Example: `LOGS_DIR="/var/log/ftp-sync"`

### PID\_FILE

* **required**
* default value `/var/run/ftp-sync.pid`

Path to the file containing the current PID of the process.<br />
Example: `PID_FILE="/var/run/ftp-sync.pid"`

### EMAIL\_LOG

* *optional*

Mail address where the logs are sent. Leave empty to disable sending mail.<br />
Example: `EMAIL_LOG="foo@foo.com"`

### DEBUG

* **required**
* default value `0`

Enable debug.<br />
Example: `DEBUG=1`

## FTP

### FTP\_HOST

* **required**

FTP host IP or domain.<br />
Example: `FTP_HOST="198.51.100.0"` or `FTP_HOST="ftp.foo.com"`

### FTP\_PORT

* **required**

FTP port.<br />
Example: `FTP_PORT=21`

### FTP\_USER

* **required**

FTP username.

### FTP\_PASSWORD

* **required**

FTP password.

### FTP\_SOURCES

* **required**

FTP sources paths to synchronize.<br />

Example for one path:
```
FTP_SOURCES="/downloads/"
```

Example for multi paths:
```
FTP_SOURCES="\
  /downloads/;\
  /other_path/;\
  /yet_another_path/;\
"
```

## FTP security

> Works only with curl method

### FTP\_SECURE

* **required**
* default value `0`

Open a secure FTP connection (SSL/TLS). Only available for curl method.<br />
Example: `FTP_SECURE=1`

### FTP\_CHECK\_CERT

* **required**
* default value `0`

Check the server certificate against the available certificate authorities.<br />
Not used if `FTP_SECURE=0`.<br />
Example: `FTP_CHECK_CERT=1`

## Download

### DL\_METHOD

* **required**
* default value `wget`

The download method. Can be `wget` or `curl`.<br />
Example: `DL_METHOD="wget"`

### DL\_USER

* *optional*

Linux owner user of downloaded files.<br />
Example: `DL_USER="ftpuser"`

### DL\_GROUP

* *optional*

Linux owner group of downloaded files.<br />
Example: `DL_GROUP="ftpgroup"`

### DL\_CHMOD

* *optional*

Permissions of downloaded files.<br />
Example: `DL_CHMOD="644"`

### DL\_REGEX

* *optional*

Apply a filter to search for files with a regular expression.<br />
Separate each regular expression with a semicolon.<br />
Leave empty to grab all files.<br />

Example for one regex:
```
DL_REGEX="Game.Of.Thrones.*.avi"
```

Example for multi regex:
```
DL_REGEX="\
  Game.Of.Thrones.*.avi;\
  Burn.Notice.*.avi;\
  The.Big.Bang.Theory.*VOSTFR.*720p.*WEB-DL.*.mkv;\
"
```

### DL\_RETRY

* **required**
* default value `3`

Number of retries in case of download failure.<br />
Example: `DL_RETRY=3`

### DL\_RESUME

* **required**
* default value `0`

Resume partially downloaded file.<br />
Example: `DL_RESUME=0`

### DL\_HIDE\_SKIPPED

* **required**
* default value `0`

Not display the downloads already made or valid in logs.<br />
Example: `DL_HIDE_SKIPPED=0`

### DL\_HIDE\_PROGRESS

* **required**
* default value `1`

Not display the progress dots during downloads.<br />
Example: `DL_HIDE_PROGRESS=1`

### DL\_CREATE\_BASEDIR

* **required**
* default value `0`

Create basename of a ftp source path in the destination folder.<br />
WARNING: Highly recommended if you have multiple ftp source paths to prevent overwriting!<br />
Does not work if `FTP_SOURCES="/"`.<br />

Example if `DL_CREATE_BASEDIR=1` and :
* The destination folder is `/tmp/seedbox/`
* `FTP_SOURCES="/downloads/;/other_path/"`
* `/downloads/` src path contains a file called `dl_file1`
* `/other_path/` src path contains a file called `other_file2`

<br />The destination structure will be :
```
[-] tmp
 | [-] seedbox
 |  | [-] downloads
 |  |     | dl_file1
 |  | [-] other_path
 |  |     | other_file2
```
 
Example if `DL_CREATE_BASEDIR=0` and :
* The destination folder is `/tmp/seedbox/`
* `FTP_SOURCES="/downloads/;/other_path/"`
* `/downloads/` src path contains a file called `dl_file1`
* `/other_path/` src path contains a file called `other_file2`

<br />The destination structure will be :
```
[-] tmp
 | [-] seedbox
 |  |  | dl_file1
 |  |  | other_file2
```

## Hash

### HASH\_ENABLED

* **required**
* default value `1`

Enable audit file already downloaded.<br />
Example: `HASH_ENABLED=1`

### HASH\_TYPE

* **required**
* default value `md5`

The hash type. Can be `md5` or `sha1`.<br />
For the `sha1` method, your need to install the required package: `apt-get install sha1sum`.<br />
Example: `HASH_TYPE="md5"`

### HASH\_STORAGE

* **required**
* default value `text`

The hash storage process. Can be `text` or `sqlite3`.<br />
For the `sqlite3` method, your need to install the required package: `apt-get install sqlite3`.<br />
Example: `HASH_STORAGE="text"`

### HASH\_DIR

* **required**
* default value `/etc/ftp-sync`

Path where hash checksums are stored.<br />
Example: `HASH_DIR="/etc/ftp-sync"`
