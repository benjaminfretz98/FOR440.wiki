# Project A
---
### This page is going to be the technical documentation necessary to recreate the execution and detection of numerous MySQL statements against the Damn Vulnerable Web Application (DWVA)
---
### `Required Environment`
---
##### The first step to the threat simulation part of this lab is to power on the following boxes
* Metasploitable
* Security Onion
* Kali Linux
##### Following this, ensure Security Onion has an adapter set to promiscuous mode so it has the capability to sniff network traffic over its adapter. I used the Kali Linux box to access the DVWA (located on Metasploitable) through a web browser. Navigate to the IP address of the Metasploitable box and you should land on the following page.
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli1.JPG)
##### Click on DWVA, and you will be redirected. Login with `admin:password`, and you will be presented with the main `Home` screen of the DWVA. Using the navigation column on the left-hand side of the page, select the option `SQL Injection`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli2.JPG)
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli3.JPG)
##### This is the main interface which the threat simulation will occur within. Here, you are presented with an interactive text entry box which will be used to exploit the SQL database hosted on this webserver.
---
### `Threat Simulation`
---
##### 
