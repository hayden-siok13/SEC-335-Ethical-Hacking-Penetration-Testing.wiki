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



### Reflections
