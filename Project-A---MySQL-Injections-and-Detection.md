# Project A
---
### This page is going to be the technical documentation necessary to recreate the execution and detection of numerous MySQL statements against the Damn Vulnerable Web Application (DWVA)
---
### `Prepare Environment`
---
##### The first step to the threat simulation part of this lab is to power on the following boxes

* Metasploitable | `192.168.8.6/24`
* Security Onion | `192.168.8.3/24`
* Kali Linux | `192.168.8.50/24`

##### Ensure the interface you want to listen with on Security Onion is set to promiscuous mode. Sguil will not capture the attack if otherwise. If you `ifconfig | grep -i promisc` and nothing is returned, you need to set your interface to promiscuous mode. `ifconfig <interface> promisc`. Once your grep output looks similar to the screenshot below, launch Sguil (icon on Security Onion desktop). Login using the configured credentials, and ensure to select ALL adapters (or at least the adapter you want to listen through).
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/grep.JPG) 
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sguil.JPG)

##### I used the Kali Linux box to access the DVWA (located on Metasploitable) through a web browser. Navigate to the IP address of the Metasploitable box and you should land on the following page.
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli1.JPG)

##### Click on DWVA, and you will be redirected. Login with `admin:password`, and you will be presented with the main `Home` screen of the DWVA. Using the navigation column on the left-hand side of the page, select the option `SQL Injection`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli2.JPG)
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli3.JPG)

##### This is the main interface which the threat simulation will occur within. Here, you are presented with an interactive text entry box which will be used to exploit the SQL database hosted on this webserver.

---
### `Threat Simulation`
---

##### This was the first SQL injection I attempted. I entered in the value `1` and it printed out to me the first entry in the SQL database that was “true”. This shows what the server is supposed to be printing back to you.
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli4.JPG)

##### The second injection is a statement that is interpreted by the SQL database as “Always True”. This is done by entering a random character, in this case it was %. This will almost definitely not equal anything in the database, so it is interpreted as “false”. The or 0=0 is included because that will be interpreted as true. This injection together will then return every entry contained in the database. 
##### The exact syntax is `%’ or ‘0’=’0`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli5.JPG)

##### The third injection I simulated was the highlighted statement in the screenshot below. This statement included some text that when interpreted by the database, it returns the version of the mysql database running. In this case, the version of the sql database running on the DVWA was 5.0.51a-3ubuntu5. 
##### The exact syntax was `%’ or 0=0 union select null, version() #`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli6.JPG)

##### The fourth injection I carried out was the same syntax as the last, but instead of adding version() # at the end of the injection, the syntax added user() #. This injection returned the name of the user account which is handling the backend PHP code interacting between the database and the webserver.
##### The exact syntax was `%’ or 0=0 union select null, user() #`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli7.JPG)

##### The fifth injection I simulated was again, same syntax as the last, but rather than providing the name of the user account, it returns the name of the MySql database being interacted with by the text box.
##### The exact syntax was `%’ or 0=0 union select null, database() #`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli8.JPG)

##### The sixth injection I simulated was a bit more advanced, and was purposed to display all of the tables contained within the information_schema databse on the MySQL server. The information_schema database is generally the database in MySQL which deals with storing the information about all the other databases on the server. 
##### The exact syntax was `%’ or 0=0 union select null, table_name from information_schema.tables #`
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli9.JPG)

---
### `Hunting SQLi`
---

##### Now that we have completed numerous successful SQL injections against the webserver on our monitored network, the logs generated from these 
requests should be viewable from multiple different sources. The two detection tools I used in this example are Zeek and Sguil.

---
### `SQLi in Sguil`
---

##### If configured properly, Sguil should have captured every single one of those SQLi injections, and more! 
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sqli10.JPG)
##### You can see by reading the Event Message pane, there are many notifications of Possible SQL Injections, all of which are destined for the webserver on the network (192.168.8.6). 
##### To investigate further, you can right-click on the `CNT` column, and `View Correlated Events`. This will show you all of the events that occurred that were very similar. You can also simply click on any event that you initially see which contains mention of an SQL injection, then check off the box `Show Packet Data` in the lower right-hand pane. This will then reveal the SQLi HTTP request against the server, which will be different depending on whichever event you investigate. 
##### This is the packet containing the injection which returned the version of the SQL database
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sguil2.jpg)
##### This is the packet containing the injection which returned the name of the backend SQL user
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sguil3.jpg)
##### This is the packet containing the injection which returned the information_schema table of the SQL server
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/sguil4.jpg)

---
### `SQLi in Zeek viewed with Kibana`
---
##### Launch Kibana and navigate to the Zeek-HTTP dashboard. 
##### From here, add a filter with the options `destination_ip is 192.168.8.6`, or whatever IP is assigned to your DVWA server. 
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/kibana1.jpg)
##### Once applied, the traffic that has occurred on the webserver is displayed. Scrolling down through the different available charts and statistic visualizations, find the `URI` list. This list will show all of the URI's that Zeek collected which were destined for DWVA's IP address. Here in lies all of the different SQL injections that were run against the webserver.
![](https://github.com/benjaminfretz98/FOR440/blob/master/440Screenshots/kibana2.jpg)

---
