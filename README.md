# InformationGathering
Information Gathering Techiques

# To perform information gathering techniques

# AIM:

To perform information gathering techniques using kali linux 

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:
Open terminal/browser and try execute necessary commands/use url to perform information gathering

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified for information gathering:

Footprinting is a part of the reconnaissance process which is used for gathering possible information about a target computer system or network.
http://www.whois.com/whois website to get detailed information about a domain name information including its owner, its registrar, date of registration, expiry, name server, owner's contact information, etc.

## OUTPUT:


## Finding IP address:
ping command is available on Windows as well as on Linux OS. Following is the example to find out the IP address of facebook.com.
##output
<img width="1036" height="556" alt="Screenshot 2026-08-06 175741" src="https://github.com/user-attachments/assets/fb891c55-bb6a-40f1-a81a-d64120cf92db" />



## Finding Hosting Company
get further detail by using ip2location.com website.
##output
<img width="1033" height="556" alt="Screenshot 2026-08-06 175820" src="https://github.com/user-attachments/assets/83ad4f1e-536d-4756-b339-3208688e2d03" />



## History of the website:
## output
https://web.archive.org/
<img width="1033" height="507" alt="Screenshot 2026-08-06 175846" src="https://github.com/user-attachments/assets/f20a2573-411e-4a6d-ac26-e7633d292870" />


# Webserver Fingerprinting:

## Netcat:
sudo nc example.com 80
GET / HTTP/1.1
Host: example.com
<img width="1037" height="565" alt="Screenshot 2026-08-06 180007" src="https://github.com/user-attachments/assets/934a9dca-8685-4f10-956f-2042a0ce546a" />



## nmap:
###output
<img width="1035" height="522" alt="Screenshot 2026-08-06 180018" src="https://github.com/user-attachments/assets/f216ebd2-bc37-41c0-96c1-1f7f6292b778" />


## Whatweb
### output
<img width="1567" height="1004" alt="ChatGPT Image Aug 6, 2026, 06_22_21 PM" src="https://github.com/user-attachments/assets/201d0e6c-9f2a-4aba-ada9-2a3014055798" />




# Tracing the Location
TCP Traceroute:
sudo traceroute -T www.flipkart.com
## output
<img width="1042" height="558" alt="Screenshot 2026-08-06 180111" src="https://github.com/user-attachments/assets/35a83d59-ec87-49ed-b3ad-560d76a03b8b" />


## UDP Traceroute:
sudo traceroute -U www.flipkart.com
## output
<img width="1042" height="586" alt="Screenshot 2026-08-06 180128" src="https://github.com/user-attachments/assets/cf62715b-b88f-4729-840c-38e1494739c5" />



## RESULT:
The information gathering techniques tools/procedure were  identified successfully
