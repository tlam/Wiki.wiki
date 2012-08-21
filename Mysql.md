* `sudo apt-get install mysql`
* If the `mysql` database is not created, a root password need to be set.  Run `mysql_secure_installation` and set a password for root.
* `grant all privileges on *.* to 'someuser'@'localhost' with grant option;`