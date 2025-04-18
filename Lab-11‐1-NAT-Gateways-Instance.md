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

## Deliverable 1: SS of your PrivateSubnet RouteTable showing it is using the NAT Instance

![image](https://github.com/user-attachments/assets/abc7ec50-5e25-4147-aebb-6c3551ec3b89)

## Deliverable 2: SS of a successful ping of 8.8.8.8 from your Private Instance

![image](https://github.com/user-attachments/assets/55a5cec9-96f9-484b-b0fd-02d4010317e1)

## Deliverable 3: SS of successful nc install on Private Instance (just running nc and getting the error is fine)

![image](https://github.com/user-attachments/assets/7f1aa085-c79f-4c94-8801-51a60e9bb064)
