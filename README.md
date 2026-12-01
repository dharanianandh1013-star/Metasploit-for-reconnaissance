# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:
<img width="732" height="562" alt="image" src="https://github.com/user-attachments/assets/9dea972c-977d-4aee-a13d-701a8b6c9bd4" />

Invoke msfconsole:
## OUTPUT:
<img width="880" height="703" alt="image" src="https://github.com/user-attachments/assets/deef5c2e-f837-41da-9b6b-24f95cbc570b" />

Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.
<img width="858" height="310" alt="image" src="https://github.com/user-attachments/assets/246d5588-9b41-4fcd-b438-c084b42bc93c" />



Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
<img width="912" height="307" alt="image" src="https://github.com/user-attachments/assets/33ce02aa-3531-43ed-a7ca-ddfcc63dae28" />
step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:
<img width="762" height="495" alt="image" src="https://github.com/user-attachments/assets/f5b63cab-61cb-484d-9cb2-1a519b22ebed" />


Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:
<img width="950" height="678" alt="image" src="https://github.com/user-attachments/assets/d5957bba-05d8-4f5a-bea5-803b0394c383" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:
<img width="1040" height="490" alt="image" src="https://github.com/user-attachments/assets/451c25ad-c0f2-4b2a-9127-4bf655bcd87b" />


The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:
<img width="1222" height="625" alt="image" src="https://github.com/user-attachments/assets/4754ab1f-6277-4a3a-b407-4daf5ed433b5" />
<img width="1300" height="448" alt="image" src="https://github.com/user-attachments/assets/0bf316d5-e8a0-4c60-b8fc-8741212ecac1" />



## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
<img width="1042" height="241" alt="image" src="https://github.com/user-attachments/assets/5cb06224-1335-45c1-bb5c-825a3957752a" />

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="1042" height="455" alt="image" src="https://github.com/user-attachments/assets/6403ce84-7cd4-40b4-bb56-42e115a0b99a" />

use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:
<img width="1012" height="327" alt="image" src="https://github.com/user-attachments/assets/ec0d1462-3376-4bb1-9112-fed6f4637fbb" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:
<img width="695" height="87" alt="image" src="https://github.com/user-attachments/assets/28e0d256-aa5f-4064-95c1-d516fc7f56fd" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:
<img width="1287" height="621" alt="image" src="https://github.com/user-attachments/assets/6d6bceed-3cbd-48f1-92dd-38358aad2ce4" />



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:
<img width="1006" height="225" alt="image" src="https://github.com/user-attachments/assets/8149b247-7666-469f-a898-b1d580675631" />





## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
