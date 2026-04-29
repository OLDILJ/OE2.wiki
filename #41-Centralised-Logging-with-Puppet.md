### Tasks:

- Create logging Puppet module
- Configure mgmt-x as log server (TCP 514)
- Configure db-x, app-x, backup-x as clients
- Use ERB template for role-based config
- Ensure rsyslog service is running
- Open firewall port 514 on server
- Apply Puppet (server first, then agents)
- Verify logs via logger and /var/log/remote/

### Acceptance Criteria:

- mgmt-x listening on TCP 514
- Logs from all nodes appear in /var/log/remote/
- Test logs successfully forwarded
- Puppet auto-restores deleted config