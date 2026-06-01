Owncloud can be accessed via the "occ" command on app-d

occ only runs under the "www-data" user

use the following commands to run occ locally
```
sudo -u www-data /var/www/owncloud/occ
```