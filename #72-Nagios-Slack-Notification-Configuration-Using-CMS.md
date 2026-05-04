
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


## Issues Encountered:
nargios4 not working. problem was file permissions problem 
<img width="573" height="164" alt="Screenshot 2026-05-05 085909" src="https://github.com/user-attachments/assets/74c97027-dd84-4a2f-87ba-c141035abf5d" />
<img width="560" height="99" alt="Screenshot 2026-05-05 085640" src="https://github.com/user-attachments/assets/3db25cf6-504d-4f80-84cb-83b72f65e6ff" />
