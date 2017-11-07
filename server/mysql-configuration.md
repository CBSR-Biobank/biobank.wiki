> [[Wiki|Home]] ▸ [[Server Installation|server-installation]]  ▸ **MySQL Configuration**

# MySQL server configuration for Biobank

1. Stop the mysql server if it is already running:

    ```bash
	sudo service mysql stop
	```

1. MySQL requires the following setting in
   `/etc/mysql/mysql.conf.d/mysqld.cnf`: In section `[mysqld_safe]` the
   following line should be added:

    ```
    lower_case_table_names=1
	sql_mode=NO_ENGINE_SUBSTITUTION
    ```

1.  Remove the old server log files `/var/lib/mysql/ib_logfile0` and `/var/lib/mysql/ib_logfile1`.

1.  Start the mysql server:

    ```bash
	sudo service mysql start
	```

If the MySQL server doesn't start, you can see the errors of your mysql server in `/var/log/mysql/error.log`.
