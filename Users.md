User authentication has primarily been sourced by a BMLT.  You can create users outside the BMLT and use Yap's internal user authentication.  

Right now you can create users through the database.  In the future you would be able to create users through the administrative interface.

To create an admin user run the following MySQL script.  Be sure to set a strong password and fill it in the variable before running this on your MySQL instance.

```mysql
SET @realname = '';
SET @username = '';
SET @password = '';
INSERT INTO users (name, username, password, permissions, is_admin) VALUES (@realname, @username, SHA2(@password, 256), 0, 1);
```

For non admin users you can use the following, the service body rights are a comma separated list of the IDs:

```mysql
SET @realname = '';
SET @username = '';
SET @password = '';
SET @service_bodies = '';
INSERT INTO users (name, username, password, permissions, service_bodies, is_admin) VALUES (@realname, @username, SHA2(@password, 256), 0, @service_bodies, 0);
```

If you would like to disable all BMLT authentication and only use local users you can set your config.php so that `static $bmlt_auth = false;`  Keep in mind that this can only be done after you upgrade from v2 to v3 first.  After the upgrade is successful you are clear to use this setting.
