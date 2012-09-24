* `sudo apt-get install mysql`
* If the `mysql` database is not created, a root password need to be set.  Run `mysql_secure_installation` and set a password for root.
* `grant all privileges on *.* to 'someuser'@'localhost' with grant option;`

### MySQL-python on Mac

1. Symlink the `mysql` under `/usr/local/`
1. Add `export DYLD_LIBRARY_PATH=/usr/local/mysql/lib/` to `.bash_profile`
1. Download and install [MySQL-python](http://sourceforge.net/projects/mysql-python/files/mysql-python/)