# Overview
This page is going to cover different DNS commands. From commands to determine the DNS server to commands that use DNS.

## Resolve-DnsName
This command is a built-in cmdlet for performing DNS lookups in PowerShell. It has more flexibility than the traditional nslookup command. For a basic hostname resolution the syntax is ``` Resolve-DnsName <hostname> ```. To expand further on this specific Types can be queried. The following list shits the different Types:
- MX can be used to get the mail exchange records. ``` Resolve-DnsName <hostname> -Type MX ```
- A is used to get the IPv4 addresses. ``` Resolve-DnsName <hostname> -Type A ```
- AAAA is used to get the IPv6 addresses. ``` Resolve-DnsName <hostname> -Type AAAA ```
- TXT is used to get the text records. ``` Resolve-DnsName <hostname> -Type TXT ```  

This command can also be run specifying which DNS server to use for the query. This will require the desired DNS server IP address to be manually given. The syntax should look as such ``` Resolve-DnsName <hostname> -Server 0.0.0.0 ```. 
### Key Parameters 
- ``` -Name ```: The hostname or IP to be resolved
- ``` -Type ```: DNS record type
- ``` -Server ```: Specific DNS server to query
- ``` -NoHostsFile ```: Skip checking the local hosts file
- ``` -DnsOnly ```: Only use DNS (skips NetBIOS, etc.)
- ``` -CacheOnly ```: Only check the DNS cache