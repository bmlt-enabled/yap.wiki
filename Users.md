User authentication has primarily been sourced by a BMLT.  You can create users outside the BMLT and use Yap's internal user authentication.  

Right now you can create users through the database.  In the future you would be able to create users through the administrative interface.

To create an admin user run the following MySQL script.  Be sure to set a strong password and fill it in the variable before running this on your MySQL instance.

```mysql
@password = '';
INSERT INTO users (name, password, permissions, is_admin) VALUES ('admin', SHA2(@password), 0, 1);
```