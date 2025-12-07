## Objective
The objective of this activity is to learn suid programs and permission vulnerabilities.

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
