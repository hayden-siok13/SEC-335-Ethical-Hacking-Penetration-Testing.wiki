# Overview
This page is going to cover DNS Enumeration, going over what it is and links to some scripts that I have made related to it.

## What is it?
DNS Enumeration is a technique used for Reconnaissance to better understand the surface area of the Target systems. DNS Enumeration returns various important information about the target like DNS record types, host names, IP addresses and much more depending upon the configuration of that target system. There are some tools and scripts available such as Nmap, that perform DNS Enumeration. 

## Why is it important?
DNS Enumeration is important for a multitude of reasons. The positive reasons include help in discovering the various host and services that are running on the domain. It makes the target surface larger thus exposing more critical information about the target. If DNS Enumeration is used maliciously. Some of the negative reasons include attackers being able to read system data. In some cases even being able to modify it. Depending on the information the attackers are able to gain access to, it can be used to leverage other attacks.

## How to Strengthen
DNS Enumeration can be strengthened by restricting Zone Transfers, not allowing untrusted hosts to perform it. It is not possible to hide from DNS Enumeration 100%. Which is why regular auditing of the DNS record is important.

### Scripts
The link [Here](https://github.com/hayden-siok13/SEC-335-Ethical-Hacking-Penetration-Testing/tree/main/week3) contains some scripts that I have made involving DNS Enumeration.
