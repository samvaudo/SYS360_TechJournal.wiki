# INSTRUCTIONS: 

**To create a VPC in AWS**

In an AWS Learner Environment, browse to VPC, and click "Create VPC"
![image](https://github.com/user-attachments/assets/fcd52bf4-f8ff-4c1a-bc53-2e29c3c03d58)

Choose "VPC and More"
![image](https://github.com/user-attachments/assets/06033ea9-1c77-45c8-9b31-ae57fb2d8774)

Choose 1, 1, 0 for A-Zones, Public Subnet, and Private Subnet respectively
![image](https://github.com/user-attachments/assets/560dd7af-2075-4065-be1a-c7f3def51e8f)

Then, "Create VPC"
![image](https://github.com/user-attachments/assets/7858db5b-fc17-4be7-ab6b-cbdd30f30687)

## SUBMIT: Screenshot of your new VPC
![image](https://github.com/user-attachments/assets/5287d957-6611-48fe-858d-740e501e13fb)

**In the VPC Console**

To access the subnet associated, click "Subnets"
![image](https://github.com/user-attachments/assets/80c2a66d-78d4-446e-a706-b858673d6281)

Then the ID that is associated with your VPC
![image](https://github.com/user-attachments/assets/9e12ba69-2f64-4905-9682-a2e2cb032303)

## SUBMIT: Screenshot of Subnets > Name
![image](https://github.com/user-attachments/assets/9cb27607-ee7b-4501-8c27-1504803a4b1b)

To access the Internal Gateways, click "Internal Gateways"
![image](https://github.com/user-attachments/assets/06893b14-3b1d-457c-b740-cc0ad3b76bdb)

Then the ID associated with your VPC
![image](https://github.com/user-attachments/assets/b2366f20-873e-4ce1-b7b7-426bfeea3c83)

## SUBMIT: Screenshot of Internal Gateways
![image](https://github.com/user-attachments/assets/b268e8d4-0714-458b-a33a-281b7e82a33b)

To access the Route Tables, click "Route tables"
![image](https://github.com/user-attachments/assets/5c4ae536-8b67-470f-8056-4f3365cc7981)

Then the ID associated with your VPC
![image](https://github.com/user-attachments/assets/b71f5d0e-31b5-4ab2-b677-55aba6c38276)

## SUBMIT: Screenshot of Route Tables
![image](https://github.com/user-attachments/assets/0fcb3969-1940-4fb8-afc9-33e74c369e0c)

** To launch an EC2 instance in your VPC ** 
** In the EC2 Instances Dashboard **

Click "Launch Instances"
![image](https://github.com/user-attachments/assets/d2e6b8d0-0ed7-4e23-937a-5dd6bd839e9e)

Then make a name like "MyWebServer"
![image](https://github.com/user-attachments/assets/06261eb5-05ee-4146-b362-fd96da677291)

Choose an Ubuntu instance type, and choose a free tier AMI
![image](https://github.com/user-attachments/assets/73c316f7-dfa2-402d-896b-ebdd0893d52d)

In Network settings, edit then choose the new VPC
![image](https://github.com/user-attachments/assets/06a85f85-49e3-4059-b818-3e05f848d486)

Attach a keypair you already have access to
![image](https://github.com/user-attachments/assets/9d86061d-cb4d-4f54-9caf-8d4b41ec0cb7)

Configure the Security group by going to "Add security group rule" with the settings below
![image](https://github.com/user-attachments/assets/6ada4d84-82fe-4946-b33f-3643cb952f04)

Then "Launch Instance"
![image](https://github.com/user-attachments/assets/cd450244-1245-4489-86a3-34bb822872db)


## SUBMIT: Screenshot of your Running Instance using your new VPC
![image](https://github.com/user-attachments/assets/7985d5a9-3e6d-4fce-860a-b19ec54c8c1a)

**In the VPC Console**

Choose "Elastic IPs
![image](https://github.com/user-attachments/assets/342dc61c-0626-465c-9fdd-d9bfef58a40b)

Then "Allocate Elastic IP address" > Allocate
![image](https://github.com/user-attachments/assets/0aa0266a-5e3c-4899-8c8b-baae6c4d96e8)
![image](https://github.com/user-attachments/assets/a56f0d40-1e68-401e-b41c-25a947d57c3b)

With the news Elastic IP Address, choose actions, then Associate Elastic IP address
![image](https://github.com/user-attachments/assets/f1fe6ad3-d833-4006-81fb-5d48d82496ee)

Confirm that "Resource type" is "Instance" and select your instance
![image](https://github.com/user-attachments/assets/9a4c48be-0bd6-4633-8e92-c4be12cb458c)

The instances is now accessible from the Elastic IP

**In a command prompt** 

SSH into your instance
![image](https://github.com/user-attachments/assets/ee76f717-f5e6-4e72-9bc5-df3988232835)

Install Apache2 and systemctl enable it (You know this)

It should be accessible!

## SUBMIT: Screenshot of apache page loaded using Elastic IP
![image](https://github.com/user-attachments/assets/6d9f9708-b0b0-4c9c-ba94-93da90012404)

**To add it to DuckDNS (duckdns.org)**

Go to duckdns.org, login, add the domain of the name of your choice, and update the ip address with the AWS IP
![image](https://github.com/user-attachments/assets/dd385874-8225-4b8f-9f69-80e256495110)

It should now appear!

## SUBMIT: Screenshot of your server web page loaded using a dns name
![image](https://github.com/user-attachments/assets/66f27385-9be7-4716-a2ec-2d3247ec760b)
