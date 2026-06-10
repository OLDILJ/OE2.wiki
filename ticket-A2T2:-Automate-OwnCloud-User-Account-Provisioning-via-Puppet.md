create oc user
```
  GNU nano 7.2                       files/create_oc_users.sh
TMP="/tmp/owncloud_users_raw.txt"

generate_password() {
  tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 12
}

> "$TMP"

for i in $(seq -w 1 20); do
  USER="ocuser$i"
  PASS=$(generate_password)

  sudo -u www-data php "$OWNCLOUD_OCC" user:add "$USER" --password-from-env <<< "$PASS"
  sudo -u www-data php "$OWNCLOUD_OCC" user:setting "$USER" core password_force_change 1

  echo "$USER,$PASS" >> "$TMP"
done

cp "$TMP" "$OUTPUT_FILE"




```