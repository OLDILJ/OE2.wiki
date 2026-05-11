
Configure Nagios to send host and service alerts to a Slack channel using your configuration management system.


### Download Nagios Slack Plugin file
Image Here
Explanation about what this does.

### Configure plugin with workplace credentials
```
Slack workspace: operationseng-rck5174.slack.com
$opt_domain: operationseng-rck5174.slack.com
$opt_token: 07mrFlJcrpv5ztfjk3dRnHqM
```
<img width="473" height="504" alt="Screenshot 2026-05-05 091806" src="https://github.com/user-attachments/assets/932c5930-8186-41e9-bc8c-71e2e344faae" />

Place the above credentials in
nano ~/nagios.pl

### Manually test plugin before deploying
First install Perl dependencies
```
sudo apt update
sudo apt install -y libwww-perl libcrypt-ssleay-perl liblwp-protocol-https-perl
dpkg -l libwww-perl libcrypt-ssleay-perl liblwp-protocol-https-perl | grep ^ii

```
Then run a manual test
```
chmod 0755 ~/nagios.pl

perl ~/nagios.pl \
-field slack_channel='#group-a' \
-field HOSTALIAS="test-mgmt-x" \
-field HOSTSTATE="UP" \
-field HOSTOUTPUT="Lab 9.1 manual test -- plugin working correctly" \
-field NOTIFICATIONTYPE="RECOVERY"
```
This should put a test message inside your slack channel

## Build the puppet slack module

### Create the module directory structure

```
sudo mkdir -p $MODPATH/nagios_slack/{manifests,files,templates}
find $MODPATH/nagios_slack -type d
```
### Place the finished plugin file into the module

```
sudo cp ~/nagios.pl $MODPATH/nagios_slack/files/nagios.pl
sudo chown -R puppet:puppet $MODPATH/nagios_slack/files/
```
then verify its there
```
ls -la $MODPATH/nagios_slack/files/nagios.pl
```

### Create install.pp
Create install.pp in $MODPATH/nagios_slack/manifests/install.pp with the following code
```
class nagios_slack::install {
  package { ['libwww-perl', 'libcrypt-ssleay-perl', 'liblwp-protocol-https-perl
  ']:
  ensure => present,
  }

  file { '/usr/lib/nagios/plugins/nagios.pl':
    ensure => file,
    owner => 'root',
    group => 'root',
    mode => '0755',
    source => 'puppet:///modules/nagios_slack/nagios.pl',
    require => Package['libwww-perl'],
  }
}
```
### Write config.pp
Create config.pp in $MODPATH/nagios_slack/manifests/install.pp with the following code
```
class nagios_slack::config {
  file { '/etc/nagios4/conf.d/slack_commands.cfg':
    ensure => file,
    owner => 'root',
    group => 'nagios',
    mode => '0644',
    content => template('nagios_slack/slack_commands.cfg.erb'),
    require => File['/usr/lib/nagios/plugins/nagios.pl'],
    notify => Service['nagios4'],
  }
}
```

### Create ERB template
The ERB template has the definitions for all of our commands
Put the erb template in $MODPATH/nagios_slack/templates/slack_commands.cfg.erb
```
### Service notification command called when a service check reaches HARD state
### Notify Slack
define command {
command_name notify-service-by-slack
command_line /usr/lib/nagios/plugins/nagios.pl \
-field slack_channel=#your-channel \
-field HOSTALIAS="$HOSTNAME$" \
-field SERVICEDESC="$SERVICEDESC$" \
-field SERVICESTATE="$SERVICESTATE$" \
-field SERVICEOUTPUT="$SERVICEOUTPUT$" \
-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}

### Host notification command Called when a host's UP/DOWN state changes 
### Notify Slack
define command {
command_name notify-host-by-slack
command_line /usr/lib/nagios/plugins/nagios.pl \
-field slack_channel=#your-channel \
-field HOSTALIAS="$HOSTNAME$" \
-field HOSTSTATE="$HOSTSTATE$" \
-field HOSTOUTPUT="$HOSTOUTPUT$" \
-field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}
```
### Create init.pp
Create init.pp at $MODPATH/nagios_slack/manifests/init.pp

```
class nagios_slack {
  contain nagios_slack::install
  contain nagios_slack::config
  Class['nagios_slack::install'] -> Class['nagios_slack::config']
}
```

### Apply nagios_slack to mgmt
Add the module to site.pp which is located at /etc/puppetlabs/code/environments/production/manifests/site.pp
```
node 'mgmt-x.oe2.org.nz' {
  include common
  include nagios
  include nagios_slack # <-- add this
}
```
Validate Everythen then apply
```
sudo puppet parser validate $MODPATH/nagios_slack/manifests/init.pp
sudo puppet parser validate $MODPATH/nagios_slack/manifests/install.pp
sudo puppet parser validate $MODPATH/nagios_slack/manifests/config.pp
sudo puppet agent --no-daemonize --verbose --onetime

ls -la /usr/lib/nagios/plugins/nagios.pl

cat /etc/nagios4/conf.d/slack_commands.cfg

sudo nagios4 -v /etc/nagios4/nagios.cfg 2>&1 | grep -E "Error|commands defined"
```
## Create Nagios Slack Contact
If you have done everything correctly we now have access to command definitions.
### Add Nagios_ontact and nagios_contactgroup to **nagios/config.pp**
Edit config.pp at $MODPATH/nagios/manifests/config.pp
Add the following code inside the nagios::config class
The slack contact represents the slcak channel as a notification recipient
An email is required even when not using email notifications
root@localhost is a harmless placeholder, no actual emails will be sent anywhere.

```
nagios_contact { 'slack':
  target => '/etc/nagios4/conf.d/ppt_contacts.cfg',
  alias => 'Slack Channel',
  service_notification_period => '24x7',
  host_notification_period => '24x7',
  service_notification_options => 'w,u,c,r',
  host_notification_options => 'd,r',
  service_notification_commands => 'notify-service-by-slack',
  host_notification_commands => 'notify-host-by-slack',
  email => 'root@localhost',
}

nagios_contactgroup { 'slackgroup':
  target => '/etc/nagios4/conf.d/ppt_contacts.cfg',
  alias => 'Slack Notification Channel',
  members => 'slack',
}
```

### Update service resources to use slackgroup`
Update config.pp to add slackgroup to "contact_groups"

```
nagios_service { 'ssh-check':
  service_description => 'SSH',
  hostgroup_name => 'my-ssh-servers',
  target => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command => 'check_ssh',
  max_check_attempts => 3,
  normal_check_interval => 5,
  retry_check_interval => 1,
  check_period => '24x7',
  notification_interval => 30,
  notification_period => '24x7',
  notification_options => 'w,u,c,r',
  contact_groups => 'slackgroup', # <-- was 'admins', now uses Slack
}
nagios_service { 'mariadb-check':
  service_description => 'MariaDB',
  hostgroup_name => 'my-db-servers',
  target => '/etc/nagios4/conf.d/ppt_services.cfg',
  check_command => 'check_mysql!-u $USER10$ -p $USER11$',
  max_check_attempts => 3,
  normal_check_interval => 5,
  retry_check_interval => 1,
  check_period => '24x7',
  notification_interval => 30,
  notification_period => '24x7',
  notification_options => 'w,u,c,r',
  contact_groups => 'slackgroup', # <-- Slack notifications
}
```
Then we have to apply the updated configuration
```
sudo puppet parser validate $MODPATH/nagios/manifests/config.pp
sudo puppet agent --no-daemonize --verbose --onetime
sudo nagios4 -v /etc/nagios4/nagios.cfg 2>&1 | \
grep -E "contacts defined|contact groups defined|Error"
cat /etc/nagios4/conf.d/ppt_contacts.cfg
```

## Final Tests
### Verify the plugin works from nagios users side
nagios runs commands as the **nagios** system user.

```
# Test the plugin as the nagios user
sudo -u nagios /usr/lib/nagios/plugins/nagios.pl \
-field slack_channel='#your-group channel' \
-field HOSTALIAS="mgmt-x.oe2.org.nz" \
-field HOSTSTATE="UP" \
-field HOSTOUTPUT="Lab 9.1: End-to-end test from nagios user" \
-field NOTIFICATIONTYPE="RECOVERY"
echo "Exit code: $?"
# 0 = message sent successfully

```

### Trigger a real nagios notification
We are going to purposefully trigger a real failure and send an actual alert.
#### Method 1 Temporarily tighten disk space threshold

```
df -h /
# If disk is currently 45% full, a threshold of 60% free will trigger WARNING
# Temporarily edit nrpe.cfg on db-x to use a very tight threshold:
ssh db-x 'sudo grep check_disk /etc/nagios/nrpe.cfg'
# Note the current threshold, then temporarily set e.g. -w 60% -c 50%
ssh db-x 'sudo sed -i "s/check_disk -w 20%/check_disk -w 60%/" \
/etc/nagios/nrpe.cfg && sudo systemctl restart nagios-nrpe-server
```
#### Method 2 Stop ssh on an agent to trigger a check failure
```
# You will need to be already connected via a second session for this to work
sudo systemctl stop ssh
# Back on mgmt-x: wait for Nagios to detect the failure (up to 5 minutes)
# Or force an immediate check via the web interface:
# Nagios -> Services -> SSH -> Re-schedule the next service check
sudo tail -f /var/log/nagios4/nagios.log | grep -i "ssh\|CRITICAL\|NOTIFICATION"
```
Make sure you revert any changes you have done after testing.
## Issues Encountered:
### nagios4 permissions problem. Fixed by changing ppt_services.cfg's group
Error Message:

<img width="573" height="164" alt="Screenshot 2026-05-05 085909" src="https://github.com/user-attachments/assets/74c97027-dd84-4a2f-87ba-c141035abf5d" />
<img width="560" height="99" alt="Screenshot 2026-05-05 085640" src="https://github.com/user-attachments/assets/3db25cf6-504d-4f80-84cb-83b72f65e6ff" />

Solution:
Changing ppt_services.cfgs permission then restarting via puppet

<img width="386" height="20" alt="image" src="https://github.com/user-attachments/assets/d1b9bf11-41bf-43a8-8e92-cad660413cf2" />

<img width="367" height="17" alt="image" src="https://github.com/user-attachments/assets/f2c7e787-797e-47bb-ad37-f874ce03f5ff" />

<img width="210" height="15" alt="image" src="https://github.com/user-attachments/assets/f946ddb1-1d26-43d6-aa46-3cfd02a04d28" />
<img width="194" height="47" alt="image" src="https://github.com/user-attachments/assets/bd09ab95-8ac8-4bda-9755-512da6d99ad2" />

