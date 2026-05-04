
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

Place the above credentials in nagios.pl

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

