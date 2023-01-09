**Objective**: To set up a PostgreSQL service for a user.

# Requirements

Superuser permissions on a Red Hat machine

***

# Procedures

## Installation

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

## User Creation and Database Creation

Inside the psql console run the following commands to create user and database.

```
postgres=# CREATE USER iagarcia WITH PASSWORD 'iagarcia';
CREATE ROLE
postgres=# CREATE DATABASE my_project OWNER iagarcia;
CREATE DATABASE
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of 
-----------+------------------------------------------------------------+-----------
 iagarcia  |                                                            | {}
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}

postgres=# \l
                                  List of databases
    Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
------------+----------+----------+-------------+-------------+-----------------------
 my_project | iagarcia | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres   | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
            |          |          |             |             | postgres=CTc/postgres
 template1  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
            |          |          |             |             | postgres=CTc/postgres
(4 rows)
```

## Enter the database and manage tables

It can be accessed with the owner user, if it does not exist then create it.

```
[ec2-user@ip-172-31-2-167 ~]$ sudo useradd iagarcia

[ec2-user@ip-172-31-2-167 ~]$ sudo su - iagarcia

[iagarcia@ip-172-31-2-167 ~]$ psql my_project
psql (13.7)
Type "help" for help.

my_project=> CREATE TABLE my_table(value integer);
CREATE TABLE
my_project=> DROP TABLE my_table;
DROP TABLE
my_project=> CREATE TABLE my_table(value integer);
CREATE TABLE
my_project=> \dt
          List of relations
 Schema |   Name   | Type  |  Owner   
--------+----------+-------+----------
 public | my_table | table | iagarcia
(1 row)

my_project=> \dS my_table;
              Table "public.my_table"
 Column |  Type   | Collation | Nullable | Default 
--------+---------+-----------+----------+---------
 value  | integer |           |          | 

```

***

# Maintenance

## Allow connections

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
To **allow applications to connect with username/password** replace `host all all 127.0.0.1/32 ident` with `host all all 127.0.0.1/32 md5` then restart the service.
```
[ec2-user@ip-172-31-2-167 ~]$ sudo tail -n 13 /var/lib/pgsql/data/pg_hba.conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 ident
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            ident
host    replication     all             ::1/128                 ident

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl restart postgresql

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl status postgresql
● postgresql.service - PostgreSQL database server
     Loaded: loaded (/usr/lib/systemd/system/postgresql.service; enabled; vendor preset: disabled)
     Active: active (running) since Mon 2023-01-09 00:42:22 UTC; 4s ago
    Process: 13216 ExecStartPre=/usr/libexec/postgresql-check-db-dir postgresql (code=exited, status=0/SUCCESS)
   Main PID: 13218 (postmaster)
      Tasks: 8 (limit: 4384)
     Memory: 17.1M
        CPU: 39ms
     CGroup: /system.slice/postgresql.service
             ├─13218 /usr/bin/postmaster -D /var/lib/pgsql/data
             ├─13219 "postgres: logger "
             ├─13221 "postgres: checkpointer "
             ├─13222 "postgres: background writer "
             ├─13223 "postgres: walwriter "
             ├─13224 "postgres: autovacuum launcher "
             ├─13225 "postgres: stats collector "
             └─13226 "postgres: logical replication launcher "
```

