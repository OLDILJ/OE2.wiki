## Part 1: Build the NRPE Puppet Module

### Task 1: Identify the correct disk device on each agent node
Before writing any NRPE configuration, you must know which disk device represents the
root filesystem on your Azure VMs. Azure VMs use different device names.
SSH into db-x and run:

#### On db-x: find the device providing the root filesystem
```
df -h /
```
#### Also show all mounted filesystems
```
df -hT
```
### Task 2: Create the nrpe module directory structure
```
MODPATH="/etc/puppetlabs/code/modules"
sudo mkdir -p $MODPATH/nrpe/{manifests,templates,files}
find $MODPATH/nrpe -type d
```
### Task 3: Write the install class
sudo nano $MODPATH/nrpe/manifests/install.pp
```
# modules/nrpe/manifests/install.pp
# Installs the NRPE server daemon and the Nagios monitoring plugins.
# Applied to monitored agent nodes (db-x, app-x, backup-x) only.
# Do NOT apply to mgmt-x.
class nrpe::install {
# NRPE server daemon -- listens on TCP 5666 for check requests
package { 'nagios-nrpe-server':
ensure => present,
}
# Monitoring plugins executed locally by NRPE
# These are the same plugins used by Nagios on mgmt-x
package { 'monitoring-plugins':
ensure => present,
require => Package['nagios-nrpe-server'],
}
}
```
### Task 4:  Create the NRPE ERB configuration template

#### Step 1: Download the base configuration file from osc server

```
# Download the base nrpe.cfg to your home directory
wget -O ~/nrpe.cfg https://osc.op-bit.nz/nrpe.cfg
# Verify the file downloaded correctly
ls -lh ~/nrpe.cfg
head -20 ~/nrpe.cfg
```
#### Step 2: Inspect Base file Then Convert To template
```
# Count the total lines
wc -l ~/nrpe.cfg
# View the key sections that will need to change
grep -n "allowed_hosts\|dont_blame\|ssl_version\|command\[" ~/nrpe.cfg
# Copy the base config into the module templates directory
sudo cp ~/nrpe.cfg $MODPATH/nrpe/templates/nrpe.cfg.erb
# Open for editing
sudo nano $MODPATH/nrpe/templates/nrpe.cfg.er
```
#### Step 3: Edit File
File Path Reminder: $MODPATH/nrpe/templates/nrpe.cfg.er

#### Change 1 — Add a Puppet-managed header at the very top of the file:
```
# /etc/nagios/nrpe.cfg
# Managed by Puppet -- do NOT edit manually.
# Generated for host: <%= @facts['networking']['hostname'] %>`
```
#### Change 2 — Update allowed_hosts to accept requests from mgmt-d only:
allowed_hosts=127.0.0.1,mgmt-d.oe2.org.nz
#### Change 3 — Confirm dont_blame_nrpe is set to 0 (do not change it to 1)
#### Change 4 — Confirm SSL is enabled (add if not already present)
```
ssl_version=TLSv1.2+
ssl_use_adh=1`
```
#### Change 5 — Add or update the four required command[] entries.