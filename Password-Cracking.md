# Overview
This page will cover different tools and techniques that we have learned about cracking passwords.

## How to grab password hashes
There are a few different ways that password hashes can be grabbed. The first way I will cover can only be done once user access to the target system has been gained, and that user has sudo/root privileges. Once that has be acquired the password hashes can be found in /etc/shadow. The hashes can be looked at on the system using ```sudo cat /etc/shadow```. When it comes to grabbing the hashes of the passwords from the target system to your system the process changes slightly depending on what access is available. 

If you have access to the root account and root-SSH is allowed, then simply using the command ```scp root@target_ip:/etc/shadow ./filename```. This will copy the hashes from shadow on the target system to your system in the current directory under whatever filename you give it. 

If root-SSH is disabled (likely in most cases) then 