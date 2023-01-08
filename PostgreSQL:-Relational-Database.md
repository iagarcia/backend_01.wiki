**Objective**: To set up a PostgreSQL service for a user.

# Requirements

Superuser permissions on a Red Hat machine

# Procedures

Inside the machine run the following commands to install the service.

```
[ec2-user@ip-172-31-2-167 ~]$ sudo dnf install -y postgresql-server
[ec2-user@ip-172-31-2-167 ~]$ sudo postgresql-setup --initdb
 * Initializing database in '/var/lib/pgsql/data'
 * Initialized, logs are in /var/lib/pgsql/initdb_postgresql.log
[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl enable postgresql.service
Created symlink /etc/systemd/system/multi-user.target.wants/postgresql.service → /usr/lib/systemd/system/postgresql.service.
[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl start postgresql.service
[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl status postgresql.service
● postgresql.service - PostgreSQL database server
     Loaded: loaded (/usr/lib/systemd/system/postgresql.service; enabled; vendor preset: disabled)
     Active: active (running) since Sun 2023-01-08 23:25:28 UTC; 5s ago
    Process: 12319 ExecStartPre=/usr/libexec/postgresql-check-db-dir postgresql (code=exited, status=0/SUCCESS)
   Main PID: 12321 (postmaster)
      Tasks: 8 (limit: 4384)
     Memory: 16.9M
        CPU: 40ms
     CGroup: /system.slice/postgresql.service
             ├─12321 /usr/bin/postmaster -D /var/lib/pgsql/data
             ├─12322 "postgres: logger "
             ├─12324 "postgres: checkpointer "
             ├─12325 "postgres: background writer "
             ├─12326 "postgres: walwriter "
             ├─12327 "postgres: autovacuum launcher "
             ├─12328 "postgres: stats collector "
             └─12329 "postgres: logical replication launcher "
[ec2-user@ip-172-31-2-167 ~]$ sudo -u postgres psql
could not change directory to "/home/ec2-user": Permission denied
psql (13.7)
Type "help" for help.

postgres=# 
postgres=# help
You are using psql, the command-line interface to PostgreSQL.
Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help with psql commands
       \g or terminate with semicolon to execute query
       \q to quit
```

# Maintenance

The configuration files are generated in `/var/lib/pgsql/data/`
```
[ec2-user@ip-172-31-2-167 ~]$ sudo ls -la /var/lib/pgsql/data/ | grep .conf
-rw-------.  1 postgres postgres  4516 Jan  8 23:24 pg_hba.conf
-rw-------.  1 postgres postgres  1636 Jan  8 23:24 pg_ident.conf
-rw-------.  1 postgres postgres    88 Jan  8 23:24 postgresql.auto.conf
-rw-------.  1 postgres postgres 28074 Jan  8 23:24 postgresql.conf
[ec2-user@ip-172-31-2-167 ~]$ sudo tail -n 13 /var/lib/pgsql/data/pg_hba.conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            ident
# IPv6 local connections:
host    all             all             ::1/128                 ident
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            ident
host    replication     all             ::1/128                 ident
```