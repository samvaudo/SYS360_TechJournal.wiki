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

![image](https://github.com/user-attachments/assets/01aa6c21-4bb0-4e56-9752-1457ae6aa9e7)

NACLs

In VPC, Go Network ACLs > Create Network ACL

![image](https://github.com/user-attachments/assets/2ca2085a-0f32-4d42-96b9-30d37771b60f)

Then create 2 ACLs, one named PublicACL, the other named PrivateACL

For editing ACLs, click the ACL ID

![image](https://github.com/user-attachments/assets/c05d269f-3c27-4146-9f3a-0b304cdd7848)

And associate them with the respective subnets

![image](https://github.com/user-attachments/assets/5cc3bdd5-e6c8-4665-9a55-0ef3acb72cde)

Configure the Public ACL to 

[SHOWN HERE](https://github.com/samvaudo/SYS360_TechJournal/wiki/Lab-11%E2%80%902-AWS-VPC-NACLs#deliverable-7--8-ss-of-public--private-nacl-rules)

## DELIVERABLE 4: SS of Blocked port 8080 to Public Instance Web from your workstation

![image](https://github.com/user-attachments/assets/b3363192-8935-45a9-950f-ff86ac841ea3)

## DELIVERABLE 5: SS of Successful port 8080 curl from Private Instance

![image](https://github.com/user-attachments/assets/a5d7565e-6932-4a73-8f79-d6c42ef3b40c)

## DELIVERABLE 6: SS of Blocked/Timed out nc on port 21 from Private Instance to cosmosweb.champlain.edu

![image](https://github.com/user-attachments/assets/19075a76-83a8-4885-b316-7cf12e7d1c09)


## DELIVERABLE 7 & 8: SS of Public & Private NACL rules

![image](https://github.com/user-attachments/assets/3f130aab-b2a3-4805-8ecd-c5b15b96d9db)

![image](https://github.com/user-attachments/assets/883f6e4f-c195-48d1-9d88-b9771fca1422)

![image](https://github.com/user-attachments/assets/7c6d5b15-9bbd-464f-a8eb-6882057ef4af)

![image](https://github.com/user-attachments/assets/1c77d5d1-d05a-4133-b8b1-3ac138efa4ac)

