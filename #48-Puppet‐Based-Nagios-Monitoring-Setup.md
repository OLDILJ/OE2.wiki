Objectives:
- Automate Nagios installation and configuration using Puppet
- Monitor db-x host
- Enable web dashboard with authentication
Scope:
In Scope:
- Puppet module (nagios)
- Install nagios4, nagios4-plugins, apache2-utils
- Configure Apache (CGI)
- Manage configs and htpasswd
- Define nagios_host (db-x)

Tasks:
1. Create Puppet module structure
2. Install puppetlabs-nagios_core
3. Implement classes:
   - install: packages + Apache setup
   - config: configs + host definition
   - service: ensure nagios4 running
4. Create htpasswd.users
5. Apply to mgmt-x node
6. Validate installation and UI access

Acceptance Criteria:
[ x ] Puppet runs successfully

<img width="607" height="276" alt="Image" src="https://github.com/user-attachments/assets/5b3953e0-e08b-45b0-9e0c-5d819496164e" />

[ x ] Nagios installed and running

<img width="717" height="114" alt="Image" src="https://github.com/user-attachments/assets/a82054d2-a598-46fc-84d2-2c9fad02c943" />

- Apache CGI enabled
- db-x visible in dashboard
- Web UI accessible
- Config validates cleanly
- Puppet is idempotent