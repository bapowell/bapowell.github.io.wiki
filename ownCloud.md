# ownCloud on OpenShift

## Notes
* The instructions below are for manually installing the latest version of ownCloud. If not interested in the latest version (or if the QuickStart has been updated to the latest), then follow the QuickStart instructions for a simpler install.

## References
* [@iandexter blog](http://blog.iandexter.net/2013/08/owncloud-on-openshift.html)
* [@ichristo github](https://github.com/ichristo/owncloud-openshift-quickstart)
* [Official OpenShift QuickStart](https://www.openshift.com/quickstarts/owncloud)

## Install

### Create app on OpenShift (and creates local git repository)
```bash
rhc app create owncloud php-5.3 mysql-5.1 cron-1.4
rhc app show owncloud
cd owncloud
rm php/index.php
rm php/health_check.php
```

### Download latest ownCloud (using 5.0.11 for these instructions)
```bash
cd ..  # back out of the owncloud app directory
mkdir owncloud-5.0.11
cd owncloud-5.0.11
wget http://download.owncloud.org/community/owncloud-5.0.11.tar.bz2
tar xjvf owncloud-5.0.11.tar.bz2
cd owncloud
rsync -av . ../../owncloud/php/
```

### 
```bash
rhc alias add owncloud your.alias.goes.here
```