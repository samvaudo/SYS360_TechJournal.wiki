# INSTRUCTIONS

To create NAT Gateway: 

VPC > NAT Gateways > Create NAT Gateway

Create the NAT Gateway as shown below, then click Create NAT Gateway

![image](https://github.com/user-attachments/assets/55a2b54c-18ef-4ee6-b36e-996a044f4a50)


To update Private subnet to use NAT Gateway: 

In VPC Dashboard, go Route Tables > Check Private Route Table > Actions > Edit Routes

![image](https://github.com/user-attachments/assets/79433eeb-d6ce-472a-a082-417d3850bdd9)

Configure a new route as shown below, then click Save Changes

![image](https://github.com/user-attachments/assets/09256a56-e863-4ab1-8ef5-0d5a0f6a66c4)

TO VALIDATE

SSH into Pub Instance, then from Pub Instance, ssh into Priv Instance. Priv Instance should be able to ping 8.8.8.8, as well as install netcat via `sudo yum install nc` 

![image](https://github.com/user-attachments/assets/ce59fb4d-fe39-4f31-a568-8b3ed6149d52)

![image](https://github.com/user-attachments/assets/2140f03d-7d1d-446c-8ec1-2f523c4e00be)


## Deliverable 1: SS of your PrivateSubnet RouteTable showing it is using the NAT Instance


## Deliverable 2: SS of a successful ping of 8.8.8.8 from your Private Instance

## Deliverable 3: SS of successful nc install on Private Instance (just running nc and getting the error is fine)