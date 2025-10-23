# Overview
This page will cover different tools and techniques that we have learned about cracking passwords.

## How to grab password hashes
There are a few different ways that password hashes can be grabbed. The first way I will cover can only be done once user access to the target system has been gained, and that user has sudo/root privileges. Once that has be acquired the password hashes can be found in /etc/shadow. The hashes can be looked at on the system using ```sudo cat /etc/shadow```