# Overview
This page is going to cover the what weevely is and an example usage.

## What is Weevely?
Weevely is an advanced web shell, where shell instances can be 'managed' as an agent instance. The initial PHP script creates a functional backdoor for dynamic remote administration and utilizes obfuscated request traffic to avoid detection. Separate modules for the framework allow for a wide range of functionality and extension opportunities. Weevely is significantly more complex and refined than other popular web shells. 

## Prerequisite
The attacker must be able to send crafted packets to the target system.

## Stages of Weevely
1. The attacker discovers a vulnerability, insecure code practice, etc.
2. The attacker uploads a shell to the web server.
3. A successful upload allows navigation to the resource, where further post-compromise activity can occur on the operating system via the command-line Weevely tool.

## Weevely Usage
- Weevely can be used to create a .php script using the generate command. The syntax for this is as follows:

``` weevely generate <password> <path/to/filename> ```

The command above will have weevely generate a backdoor script in the path given and with the filename given. If the path and file name are left blank it will create the backdoor script in the current directory and give it the name weevely.php. The password given will be needed when using weevely on the target system. When sending packets to the weevely script it will prompt for the password given in the command. After entering the password commands can be ran through the backdoor script against the target system. 

