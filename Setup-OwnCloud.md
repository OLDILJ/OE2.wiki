# 1. Database Setup on db-d
## 1.1 Create database and user
```
ssh db-d
sudo mysql -u root -p
```

sql```
CREATE DATABASE owncloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

CREATE USER 'owncloud'@'app-d' IDENTIFIED BY 'CHANGE_ME_STRONG_PASSWORD';

GRANT ALL PRIVILEGES ON owncloud.* TO 'owncloud'@'app-d';
FLUSH PRIVILEGES;
EXIT;

```