### Step 1
Open cmd or powershell then enter
```
ssh gateway.ict.op.ac.nz -p 46815 -l <username>
```
"username" is your school username
You will have to setup a password if this is your first time logging in.
### Step 2
Now that we are logged in we are inside of polytechs network.
This means we can ssh again into any server we want.
Refer to the addresses page for individual addresses
```
ssh <Server Address> -l group-d
```
### Additional information
You can also ssh between vms by sshing into their domain name
Heres an example connecting to backup-d.
```
ssh backup-d
```