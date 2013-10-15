# Installing ownCloud on OpenShift

## Notes
* The instructions below are for manually installing the latest version of ownCloud. If not interested in the latest version (or if the QuickStart has been updated to the latest), then follow the QuickStart instructions for a simpler install.

### References
* [@iandexter blog](http://blog.iandexter.net/2013/08/owncloud-on-openshift.html)
* [@ichristo github](https://github.com/ichristo/owncloud-openshift-quickstart)
* [Official OpenShift QuickStart](https://www.openshift.com/quickstarts/owncloud)

## Install

### Create app on OpenShift (creates local app git repository)
```bash
rhc app create owncloud php-5.3 mysql-5.1 cron-1.4
rhc app show owncloud
cd owncloud
rm php/index.php
rm php/health_check.php
```

### Download latest ownCloud and install to local app repository
Note: using 5.0.11 for these instructions

```bash
cd ..   # back out of the owncloud app directory
mkdir owncloud-5.0.11
cd owncloud-5.0.11
wget http://download.owncloud.org/community/owncloud-5.0.11.tar.bz2
tar xjvf owncloud-5.0.11.tar.bz2
cd owncloud   # now in owncloud-5.0.11/owncloud directory
rsync -av . ../../owncloud/php/
cd ../..
# optional clean-up:  rm -rf  owncloud-5.0.11.tar.bz2  owncloud-5.0.11/
cd owncloud
```

### Add OpenShift-specific files
Note: Obtain these files from one of the repositories listed above under References

**autoconfig.php**

`owncloud/php/config/autoconfig.php`
* see http://doc.owncloud.org/server/5.0/admin_manual/configuration/configuration_automation.html

**OpenShift [action hooks](https://www.openshift.com/developers/deploying-and-building-applications)**

__**Note: Make these action hook files executable**__

`owncloud/.openshift/action_hooks/pre_build`
* Restores an existing configuration file (located in the $OPENSHIFT_DATA_DIR directory) and removes the autoconfig.php script above for succeeding pushes.

`owncloud/.openshift/action_hooks/deploy`
* Ensures that the MySQL cartridge is available.

`owncloud/.openshift/action_hooks/post_deploy`
* During the first push, it will auto-configure (using autoconfig.php) the ownCloud instance. For succeeding deployments, it will ensure that an existing configuration is used (creates a symbolic link from `$OPENSHIFT_REPO_DIR/php/config/config.php` to `$OPENSHIFT_DATA_DIR/$OPENSHIFT_APP_NAME-config.php`)

**Cron**

Some ownCloud apps such as News require background jobs to run regularly (this was the reason OpenShift's cron-1.4 cartridge was included above when creating the app)

__**Note: Make cron script file executable**__

To run every 15 minutes add the following job script:

`owncloud/.openshift/cron/minutely/owncloud.sh`

Make sure to enable the system cron in ownCloud's Admin settings page (note that this was set by default for v5.0.11 install)

### Commit and deploy to OpenShift
Note: Make sure git user.name and user.email have been set appropriately.

```bash
(assume currently in the owncloud app directory)
git add .
git commit -a -m "Initial deploy of ownCloud v5.0.11 to OpenShift"
git push
```

### Log in and start using ownCloud on OpenShift

* Go to https://owncloud-$yourdomain.rhcloud.com
* Use admin/OpenShiftAdmin as the default first-time credentials. **Change this ASAP (under "admin" drop-down menu, select Personal)**


## Other considerations

### Force SSL so all access is via https URL  (strongly encouraged)

This can be changed in one of two ways:

1. Add `'forcessl' => true,'` to the ownCloud config file: `$OPENSHIFT_DATA_DIR/$OPENSHIFT_APP_NAME-config.php`
2. Using https (https://owncloud-$yourdomain.rhcloud.com), log in to your ownCloud instance and in the Admin menu (admin -> Admin) check the "Enforce HTTPS" box under the Security heading. Note that this adds the 'forcessl' entry to the config file.


### Add alias to give your ownCloud site its own web address

```bash
rhc alias add owncloud your.alias.goes.here
```
Note that you'll also need to change your domain's DNS configuration (e.g. add a CNAME entry to point to https://owncloud-$yourdomain.rhcloud.com)
