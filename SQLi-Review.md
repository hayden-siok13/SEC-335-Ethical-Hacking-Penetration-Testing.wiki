# Objective
The objective of this lab is to review MySQL as it is a common method of exploitation. 

# Lab Procedure

## Enabling/Starting MySQL
To start off this lab we had to make sure that mysqld was enabled and started then we could go through with installing mysql. For us the VMs we were working on already had mysql installed. This meant we only had to enable and start mysqld before we could start working with mysql. 
- To enable mysqld the following syntax was used: ``` sudo systemctl enable mysqld ```
- To start mysqld the following syntax was used: ``` sudo systemctl start mysqld ```

## Logging In/Setting Password for MySQL
Once mysqld was enabled and started we moved on to logging in to MySQL as root. Once we were logged in as the root user we changed the login password for root in MySQL. The following steps will show the commands used to login and change the root password.
- To Login: ``` sudo mysql -u root ```
- To Change Root Password in MySQL:
```sql  
SET PASSWORD FOR 'root'@'localhost' = PASSWORD('mypass');
FLUSH PRIVILEGES;
```

## Setting Up  An Environment For SQL Injections
After finishing up with setting a root password for MySQL we exited the MariaDB database and returned to the normal kali terminal. The next steps were to set up a website that we could practice running SQL injections against. The first thing we did for this set up process was to make a new directory, I did this using this syntax ``` sudo mkdir -p ~/SEC-335-Ethical-Hacking-Penetration-Testing/week9 ```. Once the directory was created I went into the directory, once in the directory I cloned a github repo containing the needed setup for this lab. 
