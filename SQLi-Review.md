## Objective
The objective of this lab is to review MySQL as it is a common method of exploitation. Along with testing some simple SQL Injections.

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
After finishing up with setting a root password for MySQL we exited the MariaDB database and returned to the normal kali terminal. The next steps were to set up a website that we could practice running SQL injections against. The first thing we did for this set up process was to make a new directory. Once the directory was created I went into the directory, once in the directory I cloned a github repo containing the needed setup for this lab inside of the newly created directory. Once done cloning I went into the new directory _sqli-labs-php7_. Now in the _sqli-labs-php7_ directory I had to change a file containing database credentials. I changed the set dbpass in this file to match the password set earlier in the lab. Once these steps were completed it was time to start the php webserver that will server as the testing grounds for our SQL injections. 

- To Create New Directory: ``` sudo mkdir -p ~/SEC-335-Ethical-Hacking-Penetration-Testing/week9 ```
- Github Repo Cloning: ```sudo git clone https://github.com/skyblueee/sqli-labs-php7.git ```
- To Edit db-creds.inc: ``` sudo nano sql-connections/db-cred.inc ```
<img width="792" height="182" alt="image" src="https://github.com/user-attachments/assets/6dd0745a-fd79-40ae-bade-f1664a3631e4" />

- To Start The Application: ``` sudo php -S 127.0.0.1:8090 -t . ```

Once the Application has been started going to the IP and port specified in the prior command in a web browser should connect to the Application. Before we start doing SQL injections we need to add some error handling and a debug statement for the raw SQL in the Lesson 1 index.php.
- To Edit index.php For Less-1: ``` sudo nano ~/SEC-335-Ethical-Hacking-Penetration-Testing/week9/sqli-labs-php7/Less-1/index.php ```
- What to Add in index.php:
<img width="754" height="614" alt="image" src="https://github.com/user-attachments/assets/c6926d58-1964-45ae-bb5d-0fde8862edcf" />

## Deliverables

1. Display the Login name and password for arbitrary user:
<img width="1253" height="503" alt="image" src="https://github.com/user-attachments/assets/f4a0dfac-ed57-43d8-89a6-bc0892c851f2" />

2. Error condition when number of columns are exceeded
<img width="1431" height="320" alt="image" src="https://github.com/user-attachments/assets/0342415d-a73d-4bef-a4ac-da0f096a384d" />

3. A Union select that displays your own value for login name and password
<img width="1060" height="476" alt="image" src="https://github.com/user-attachments/assets/4907e12f-1885-49a3-b613-5fc0abb71e98" />

4. Another union that displays the mysql user and database
<img width="1134" height="459" alt="image" src="https://github.com/user-attachments/assets/8f347360-210c-4f9b-bc38-8d40d96968b9" />

5. A union that dumps all the tables in the current database
<img width="1414" height="806" alt="image" src="https://github.com/user-attachments/assets/d55abf9c-069f-4719-b500-0a5f970b8c8e" />

[Url used to get desired results](http://127.0.0.1:8090/Less-1?id=-1%E2%80%99%20UNION%20ALL%20SELECT%20%201,%E2%80%99root@localhost%E2%80%99,%20GROUP_CONCAT(Table_name%20SEPARATOR%20%E2%80%99%20%E2%80%99)FROM%20information_schema.tables%E2%80%93+)

6. A union that dumps all the usernames and passwords
<img width="1423" height="352" alt="image" src="https://github.com/user-attachments/assets/70c1679a-57eb-4f13-9a02-b961e7367017" />

7. Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1
●    Run this using Medium Difficulty and Intermediate Enumeration.
●    Figure out how to dump the contents of the users table in the security database.
●    Provide a screenshot showing the results of dumping the user's table.
<img width="747" height="158" alt="image" src="https://github.com/user-attachments/assets/0d5db499-2de4-4579-8b06-0e96c255bbdf" />

<img width="265" height="330" alt="image" src="https://github.com/user-attachments/assets/aee1a103-cbed-496f-b280-0d6ce7fcfc83" />






