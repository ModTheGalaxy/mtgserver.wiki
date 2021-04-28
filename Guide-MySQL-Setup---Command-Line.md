**MySQL Setup - Command line**

To access the SQL database, open a new terminal window and use the following commands.

`sudo mysql -u root`

`show databases;`

`use swgemu;`

`show tables;`

`select * from galaxy;`

`update `galaxy` set `name` = 'Mod the Galaxy Testcenter' where `galaxy`.`galaxy_id` = '2';`

`update galaxy set address = '192.168.1.226' where galaxy.galaxy_id = '2';`

`select * from galaxy;`

`exit;`

Once an account has been created you can set the admin level by issuing these commands.


`sudo mysql -u root`

`show databases;`

`use swgemu;`

`show tables;`

`select * from accounts;`

`update `accounts` set `admin_level` = '15' where `accounts`.`username` = 'yourAccountNameHere';`

`exit;`














