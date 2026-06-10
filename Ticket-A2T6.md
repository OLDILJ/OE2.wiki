### errors at the start
puppet not working and disk space was at 99%

disk space was max from error logs spamming about puppet being down.

<img width="601" height="102" alt="image" src="https://github.com/user-attachments/assets/3401f631-fa18-470f-ae58-53be729f3b62" />

and there was a diskbomb that was removed.


## #127: TICKET-A2T6: Implement Automated Security Updates Across 4 Servers Using Puppet
all this took place in /etc/puppetlabs/code/environments/production/modules

making /modules/system_update/manifests/init.pp
<img width="791" height="577" alt="image" src="https://github.com/user-attachments/assets/0648d921-15bb-4216-aa99-59afd047c960" />
 
and made /modules/system_update/files/update.sh
```
#!/bin/bash

LOG_DIR="/var/log/system_updates"
LOCK_FILE="/var/log/system_updates/last_run.timestamp"
NOW=$(date +%s)
INTERVAL=$((48 * 3600))

mkdir -p "$LOG_DIR"

# Check last run time
if [ -f "$LOCK_FILE" ]; then
    LAST_RUN=$(cat "$LOCK_FILE")
    DIFF=$((NOW - LAST_RUN))

    if [ "$DIFF" -lt "$INTERVAL" ]; then
        echo "$(date): Skipping update (ran less than 48 hours ago)" >> "$LOG_DIR/skipped.log"
        exit 0
    fi
fi

# Run update
echo "$(date): Starting apt-get update" >> "$LOG_DIR/update.log"
apt-get update >> "$LOG_DIR/update.log" 2>&1

# Save timestamp
echo "$NOW" > "$LOCK_FILE"

echo "$(date): Update complete" >> "$LOG_DIR/update.log"
```

applied that to all servers using puppet agent
<img width="802" height="457" alt="image" src="https://github.com/user-attachments/assets/ea8a1e44-681c-47a1-98b2-fd46a49c3ea2" />


Timer is active: systemctl list-timers
Service executed successfully: update.service
Script exists in /usr/local/bin
Logs are written in /var/log/system_updates

<img width="851" height="102" alt="image" src="https://github.com/user-attachments/assets/df67c560-3d93-4ddb-9c17-f9eddd9c5385" />
(work on all but app-d)
