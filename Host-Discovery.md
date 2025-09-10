# Objective
The objective of this lab was to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.

## Ping
The first part of the lab was to use Ping to identify all of the hosts on the network. This was done using the following bash script:
```bash
#!/bin/bash

for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip | grep "64 bytes" | cut - d' ' -f4 | cut -d':' -f1 >> sweep.txt; done 

```
This script pings 10.0.5.2-10.0.5.50 and saves the results to a text file named sweep.txt. 
### Script Breakdown
- ``` for ip in $(seq 2 50); do ```Creates a for loop _ip_ that will iterate through numbers 2 to 50. (seq 2 50) will make a sequence from 2 to 50: 2,3,4,5...50.  
- ``` ping -c 1 -W 1 10.0.5.$ip ``` This pings each IP address 10.0.5.2-10.0.5.50. _-c 1_ sends only one ping packet. _-W 1_ waits a maximum of one second for response. _$ip_ is the variable and substitutes the current loop number.  
- ``` | grep "64 bytes"``` This filters the ping output so that only successful pings are shown.  
- ``` | cut -d' ' -f4``` This splits the line by spaces and takes the 4th field.  
- ``` | cut -d':' -f1``` This splits by the colon and takes the first field.  
- ``` >> sweep.txt``` This takes the output IP addresses and puts them in a text file named sweep.txt.

## FPing
The next part of the lab was to do the same as we did with ping but to use the fping command this time. The fping script I used was as follows:
```bash 
#!/bin/bash

fping -a -q -g 10.0.5.2 10.0.5.50 >> sweep2.txt
```
This script also pings all hosts from 10.0.5.2 to 10.0.5.50 recording any successful results to sweep2.txt.
### Script Breakdown
- ```fping``` Is a network utility that sends pings to determine if hosts are reachable. It is faster than a standard ping command when checking multiple hosts.
- ```-a``` Shows only the alive/reachable hosts in the output/results. Hosts that do not respond will not be displayed. Useful when checking for only reachable hosts. 
- ```-q``` Is used to enable Quiet Mode. This makes the command not show each result per host during the ping process. It makes the command only shows the final results. 
- ```-g``` This is used to enable Generate Mode. This is the part of the command that lets me specify a range of IP addresses to ping. 
- ```10.0.5.2 10.0.5.50``` This is the range of IP addresses that I am having fping scan. It will ping from 10.0.5.2,10.0.5.3,10.0.5.4...10.0.5.50 for a total of 49 IP addresses.
- ```>> sweep2.txt``` This is used to make the command output to a file named "sweep2.txt". Specifically the ```>>``` part of the command means that it will add the output to the end of the file, rather than overwriting it. 

## Nmap
 For the next part of the lab the goal is the same. To ping 10.0.5.2-50 and record the results to sweep3.txt. For this part of the lab this was to be done using an nmap script. I did this using the following script:
```bash
!#/bin/bash

nmap -n -vv -sn 10.0.5.2-50 | grep "Nmap scan report for" | awk '{print $5}' >> sweep3.txt
```
### Script Breakdown
- ```nmap``` This is the Network Mapper command. It is a powerful network discovery and security auditing tool.
- ```-n``` This makes the command never do DNS resolution. Meaning that nmap will not perform any reverse DNS lookups on the IP addresses, making the scan much faster.
- ```-vv``` This is used for Very Verbose mode. Which increases the verbosity level to show more detailed output during the scan.
- ```-sn``` This is used to do a ping scan(also known as a ping sweep). This disables port scanning and only checks if hosts are up using ping-like probes.
- ```10.0.5.2-50``` This is the range of IP addresses to scan. 
- ``` | ``` This is a pipe operator. It sends the output of the nmap command to the next command.
- ```grep "Nmap scan report for"``` This filters the nmap output to only show lines containing "Nmap scan report for", which are the lines that indicate a live host was found.
- ``` | ``` This is another pipe that sends the filtered output to the next command. 
- ```awk '{print $5}'``` This uses awk to extract the 5th field from each line. In nmap's "Nmpa scan report for X.X.X.X" output. As the IP address is listed in the 5th field I am using awk to just output that in the end. 
- ```>> sweep3.txt``` Creates a file named sweep3.txt if it does not already exist and outputs the results there. If sweep3.txt already exists then it will add it to the end of the file.



# Reflections
