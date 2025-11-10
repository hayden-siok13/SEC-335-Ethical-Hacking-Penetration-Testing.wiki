# Overview
This page will cover different tools and techniques that we have learned about cracking passwords.

## How to grab password hashes
There are a few different ways that password hashes can be grabbed. The first way I will cover can only be done once user access to the target system has been gained, and that user has sudo/root privileges. Once that has be acquired the password hashes can be found in /etc/shadow. The hashes can be looked at on the system using ```sudo cat /etc/shadow```. When it comes to grabbing the hashes of the passwords from the target system to your system the process changes slightly depending on what access is available. 

### Have Root Access
If you have access to the root account and root-SSH is allowed, then simply using the command ```scp root@target_ip:/etc/shadow ./filename```. This will copy the hashes from shadow on the target system to your system in the current directory under whatever filename you give it. 

### Do Not Have Root Access
If root-SSH is disabled (likely in most cases) or you do not have the password for the root account. But you do have the credentials for a user with sudo privileges. The password hashes can be grabbed using the command ```ssh user@target " sudo cat /etc/shadow" > filename```. If this does not work, use the method below with the same sudo user. 

Another way that the hashes can be grabbed is through copying shadow to /tmp/shadow on the target system and then using /tmp/shadow as the target for copying. This would need to be done if root shh is disabled, the account for the ssh transfer is a non-root account, or file permissions would prevent direct SCP access. In this case start a ssh session to the target using the gathered sudo user credentials. Once ssh'd into the target system copy shadow to /tmp using the command ```sudo cp /etc/shadow /tmp/shaodw```. The file will be copied but due to /etc/shadow being a file owned by root the /tmp/shadow will have resctrictions to reading the file. This must be changed to copy the file off of the system. Use the command ```chmod 644 /tmp/shadow``` to make the file readable. From there you can go back to your system and use the command ```scp user@target_ip:/tmp/shadow ./filename``` to copy the file your current directory under the filename given. If using this method **DO NOT** forget to go back to the ssh session and clean up by removing the /tmp/shaodw file. This clean up can be done using the command ```sudo rm /tmp/sahdow``` if the ssh session is still open. Alternatively if you have closed the ssh session the clean can be done using the command ```ssh user@target_ip "sudo rm /tmp/shadow"```. 

### How to only grab specific hashes
If you want to grab password hashes from shadow for specific accounts that can be done using the following commands. The process will be very similar to the one shown above with slight changes to specify which hashes to grab. The commands used to do this are as follows:
``` 
grep -E '^(user|user|user)' /etc/shadow > /tmp/shadow
chmod 644 /tmp/shaodw
 # from attacking machine
scp user@target_ip:/tmp/shadow ./filename
 # clean up
ssh user@target_ip "sudo /tmp/shadow"
```

## Shadow File Format
![](https://www.cyberciti.biz/faqs/uploaded_images/shadow-file-718705.png)

The Shadow file stores secure user account information. All fields of the users account information is separated by a colon (:). There is one entry per line for each user listed in the /etc/passwd file. A general Shadow entry looks as the image shows above. The sections of the Shadow entry can be broken down as follows:
1. **Username**: A valid account name. The accounts that show up in the Shadow file are system accounts. 
2. **Password**: The encrypted password in hash format. The usual password format is set to $id$salt$hashed. $id is the algorithm prefix used on GNU/Linux. The following are the most common $id:
- "$1$" is MD5
- "$2a$" is Blowfish
- "$2y$" is Blowfish
- "$5$" is SHA-256
- "$6$" is SHA-512
- "$y$" is yescrypt 
3. **Last Password Change**: The date of the last password change. Expressed as the number of days since January 1st, 1970. The value 0 in the last password change field has a special meaning, which is that the user should change their password the next time they log into the system. An empty field means that the password aging feature is disabled. 
4. **Minimum**: The minimum number of days required between each password change.(The number of days left before the user has to change their password again) An empty field or a password of 0 means that there is no minimum password age. 
5. **Maximum**: The maximum number of days a password is valid. After that user is forced to change their password again. 
6. **Warn**: The number of days before password is to expire that user is warned their password must be changed.
7. **Inactive**: The number of days after password expires that account is disabled.
8. **Expire**: The date of expiration of the account, expressed as the number of days since Jan 1, 1970. 

## The Use of Unshadow
Unshadow is a command that is used to combine the contents of Unix's /etc/passwd and /etc/shadow into a single file, in a consolidated format. This combined output can then be used as an input for password cracking tools. The primary use of this command comes from security professionals to audit system passwords. After creating the combined file it can then be used with password cracking tools to identify weak passwords. In severe cases it can also be used for password recovery purposes. /etc/shadow isa protected file. This means that unshadow needs to be run with root privileges. Another aspect for consideration with unshadow is security. Unshadow is commonly used by malicious actors for credential dumping. As a result the execution of unshadow is monitored by security systems as a potential indicator of a security breach. If unshadow is being used for penetration testing it would be best to copy /etc/passwd and /etc/shadow off of the target system and running unshadow against the copied files on the host system. The output file from running unshadow will be a series of lines in the traditional passwd file format. The difference is that the encrypted password hash that is normally shown as an 'x' will be replaced with the actual hash from the shadow file. 

```
# Basic Syntax
unshadow password-file shadow-file
# Example Usage
unshadow /etc/passwd /etc/shadow > combined.txt
```

## Cracking with JohnTheRipper and Hashcat
This section will cover the usage of JtR and Hashcat for cracking passwords. Before these tools can crack passwords the passwd and shadow files must be put together using unshadow. 

### JohnTheRipper
John The Ripper is a command-line password cracking utility that supports various attack modes for auditing and recovering passwords from hashes. To run JtR with its default settings on a file containing password hashes the following syntax can be used: ``` john password-file-name ```. JtR has several modes. The first mode is Wordlist Mode (Dictionary Attack), this mode attempts passwords from a provided list with the option for mangling rules. The syntax for this is ``` john --wordlist=path-to-wordlist hash-file ```. Where path-to-wordlist is the path to where the wordlist file is saved, and hash file is the file containing the password hashes to be cracked. With Rules the syntax is ``` john --wordlist=path-to-wordlist --rules hash-file ```. Another mode is Incremental Mode (Brute-force) which is JtR's equivalent of a brute-force attack, systematically trying character combinations based on a pre-defined or custom character set. The syntax for this is ``` john --incremental hash-file ```. A predefined character set can be specified using options such as ``` --incremental:Alpha ```. There is also a Single Crack Mode that generates candidate passwords based on user-specific details found in the password file. The syntax for this is ``` john --single password-file ```. 

### Hashcat
Hashcat is another command-line password cracking utility. The basic syntax for the command is ``` hashcat {options} hash-file input-file ```. The key options are as follows in the list below:
- ``` -a ```: Specifies the attack mode ``` 0 ```(dictionary), ``` 1 ```(Combinator), ``` 3 ```(Brute-Force), ``` 6 ```(Hybrid Wordlist + Mask). 
- ``` -m ```: Specifies the hash type ``` 0 ```(MD5), ``` 1000 ```(NTLM), ``` 1400 ```(SHA256). In modern version of hashcat this can be omitted for auto-detection.
- ``` -o ```: Specifies the output file for cracked passwords. Ex. ``` -o cracked-passwords.txt ```
- ``` --remove ```: Deletes the hash from the list/file once it is cracked.
- ``` --status ```: Displays the current status of the attack. 

# Reflection
I did not have any major issues with the lab. The only issue I really ran into was not specifying a wordlist for hashcat to use the first time around that I tried to crack passwords with it. This resulted in the command running for over 15 hours with still no results. After running it again using a word list the time it took to crack the passwords was significantly reduced. Other than this one small hiccup I did not run into any other problems with the lab. 
