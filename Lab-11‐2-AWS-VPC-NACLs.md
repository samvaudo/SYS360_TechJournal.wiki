# INSTRUCTIONS: 

KEY: 

WEB INSTANCE:
* Private IP: 10.0.1.85
* Public IP: 3.210.183.114

JUMP INSTANCE:
* Private IP: 10.0.1.243
* Public IP: 44.195.82.75

Private Instance: 
* IP: 10.0.2.117

There should be two public instances on the public subnet (Auto assigned IPs), one as a web server, and one as a jump box

ON WEB INSTANCE

SSH into server, and install Apache with `yum install httpd`

![image](https://github.com/user-attachments/assets/a5ee632d-1e20-45e9-92ac-bd76cfa680b1)

Configure a web page as shown below in `var/www/html/index.html`

![image](https://github.com/user-attachments/assets/5a1d3ee4-7278-4ebd-aa56-f6efabc71909)

Modify the `/etc/httpd/conf/httpd.conf` file with `Listen 8080` under the default listen port

![image](https://github.com/user-attachments/assets/5a0bd09b-4ded-435c-a3d4-b018bb2e22a0)

ON JUMP INSTANCE

Scp the key pair if not done already, as well as chmod 400 on the .pem file

Then, confirm you can SSH into the WEB instance via it's private IP, as well as SSH into the Private instance.

![image](https://github.com/user-attachments/assets/92aebcd8-3fd6-4669-aa53-138868e71e2c)

To edit the security groups: 

Create the Security Group named "Public-Web" with the following rules, then click Create Security Group

![image](https://github.com/user-attachments/assets/8eb2e065-6f2c-4811-ae27-83ed524dfa8d)

Create the Security Group named "Public-Bastion" with the following rules, then click Create Security Group

![image](https://github.com/user-attachments/assets/c05538cb-ee67-4011-a95e-ad0fd01bdab5)

Create the Security Group named "Private" with the following rules, then click Create Security Group

![image](https://github.com/user-attachments/assets/c05538cb-ee67-4011-a95e-ad0fd01bdab5)

NOTE: for all of the SGs, ensure the VPC is correct

## DELIVERABLE 1: SS of successful loading of webpage from port 80 & port 8080

![image](https://github.com/user-attachments/assets/2708f97a-86e2-4845-82d6-04d54424f40a)

## DELIVERABLE 2: SS of Curl from Private instance to Public Instance webpage on port 80 and 8080

![image](https://github.com/user-attachments/assets/4e3b7dc6-803e-4a65-a5e4-507c070ff7b7)



## DELIVERABLE 3: SS of cosmosweb FTP banner from Private Instance

## DELIVERABLE 4: SS of Blocked port 8080 to Public Instance Web from your workstation

## DELIVERABLE 5: SS of Successful port 8080 curl from Private Instance

## DELIVERABLE 6: SS of Blocked/Timed out nc on port 21 from Private Instance to cosmosweb.champlain.edu

## DELIVERABLE 7 & 8: SS of Public & Private NACL rules