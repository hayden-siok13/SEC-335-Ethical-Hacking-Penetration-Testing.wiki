## Objective
The objective of this activity is to learn suid programs and permission vulnerabilities and detection methods. 

# Deliverables

### 1.
Using the code [HERE](https://github.com/hayden-siok13/SEC-335-Ethical-Hacking-Penetration-Testing/blob/main/week10/effective_user.c) create a file called effective_user.c and compile and execute the file as a normal user and using sudo. Provide a screenshot.

<img width="580" height="179" alt="image" src="https://github.com/user-attachments/assets/ae43d970-90b7-4f63-9734-2853ff744f55" />

The screenshot above shows the program being run as a regular user and with sudo, as well as the output of doing so. 

### 2.
What are the octal (numeric) permissions of the effective_user program?

<img width="587" height="58" alt="image" src="https://github.com/user-attachments/assets/1da80bd3-6b46-421f-8356-5a487cbc95c2" />

The octal permissions of the effective_user program is 755. This was calculated using the following scheme:
- ``` r ```(read) = 4
- ``` w ```(write) = 2
- ``` x ```(execute) = 1
- ``` - ```(no permission) = 0

For this case that made it:
- User: ``` rwx ``` = 4+2+1=7
- Group: ``` r-x ``` = 4+0+1=5
- Other: ``` r-x ``` = 4+0+1=5

Combining these numbers gives the octal permission of 755. 

### 3. 
Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user. Provide a screenshot.

<img width="579" height="302" alt="image" src="https://github.com/user-attachments/assets/7f1487f4-1869-40ad-ae9e-a74d5fdc15c9" />

To change the user and group for the file effective_user the following syntax was used:
``` sudo chown root:root effective_user ```

The command used to add the suid bit to the program is as follows:
``` sudo chmod u+s effective_user ```

The program was then run using the ./ syntax. 

### 4:
Hit the internet and find a means to search for suid programs across your kali system. Do so as a normal user as this is a privilege escalation technique you might use. Provide a screenshot showing your command and listing.

<img width="634" height="588" alt="image" src="https://github.com/user-attachments/assets/29774312-ddb1-42d2-b8f1-0bc06c0cb0a6" />

After doing some research the command that I ended up using to search for suid programs across my kali system is as follows:
``` find / -perm -u=s -type f 2>/dev/null ```

### 5:
A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.

<img width="582" height="545" alt="image" src="https://github.com/user-attachments/assets/6530114b-eeeb-46a2-b58b-fd7ececb7153" />

The suid program that has been hidden on 10.0.17.200 is booger, highlighted in the red box in the screenshot above. 


### 6:
This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.

<img width="580" height="182" alt="image" src="https://github.com/user-attachments/assets/290c2180-1ea2-4439-88e7-91cecc2fb8a5" />

The screenshot above shows the creation of the test.txt file, the changing of the permissions, and the finding of the file using the find command. The syntax for the find command used is as follows:
``` find /etc -type f -perm -o+w 2>/dev/null ```

### 7. 
A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'.

<img width="633" height="20" alt="image" src="https://github.com/user-attachments/assets/d4156927-7de4-4b29-a84a-f25839b3bf39" />

<img width="220" height="21" alt="image" src="https://github.com/user-attachments/assets/cf6d6863-f61a-4901-89ae-91c0726f4255" />

The first screenshot above shows the command used to find the world writeable file that was hidden on Rocky. The syntax for the command is 
``` find / -type f -perm -o+w -name "s*" 2>/dev/null ```
The second screenshot above shows the file that was hidden on Rocky is solitaire. 