# INSTRUCTIONS

**NOTE: IF COMING FROM LAB 10-1, TERMINATE ALL EC2 INSTANCES BEFORE CONTINUING**

**In VPC Dashboard**

Click "Your VPCs"
![image](https://github.com/user-attachments/assets/1415c926-39eb-4e42-b854-50cecf031b9f)

Then "Create VPC", just like last time
![image](https://github.com/user-attachments/assets/84f6780d-f884-4672-a6bf-4ae895e1d9ed)

HOWEVER, make sure VPC Only is set
![image](https://github.com/user-attachments/assets/3045923a-045c-4fe4-8fbe-99eedacb6a95)

Set the following settings below to match
![image](https://github.com/user-attachments/assets/21a9d098-cfc5-4a66-a5b9-fb1dbfa614d3)

Then click "Create VPC"
![image](https://github.com/user-attachments/assets/05f4d269-4e73-482d-88d1-36ae599f13b5)

You should see "testVPC" in the "My VPCs" tab
![image](https://github.com/user-attachments/assets/226219b0-350c-408f-ab91-6f92d76828ba)

**To create the subnet**

Click "Subnets"
![image](https://github.com/user-attachments/assets/d7f0da7c-6ed0-4289-963d-1660a4e492df)

Then "Create subnet". This was done automatically last time
![image](https://github.com/user-attachments/assets/3b9398a2-a0c1-4968-9034-45aa899353d3)

Select your VPC you just created
![image](https://github.com/user-attachments/assets/78d78710-9e4c-4adc-a444-1abc95e13667)

Make the public subnet as shown below, then click "Create Subnet"
![image](https://github.com/user-attachments/assets/8c6fec7c-6924-4a7e-8a78-ac573dcc6bc5)

Then repeat the last 3 steps, but now with a different Private Subnet configuration as shown below, then click "Create subnet"
![image](https://github.com/user-attachments/assets/46cf1a53-3575-4e01-8b7f-7560dca3c7c3)

**To create & attach Internet Gateway**

Click "Internet Gateways" Then "Create internet gateway"
![image](https://github.com/user-attachments/assets/d4aea3f7-5f43-4d5c-a3e1-9cf1cd2c4292)

Configure the gateway as shown, then click "Create internet gateway"
![image](https://github.com/user-attachments/assets/7e80f75a-ebe1-4514-a6c5-cd26496db399)

Back at the "Internet Gateways" tab, select the checkbox with the new gateway, then hit Actions > Attach to VPC
![image](https://github.com/user-attachments/assets/d35cde0f-1887-4391-9ac0-7c0180ed19d1)

Select the test VPC we created, then click "Attach internet gateway"
![image](https://github.com/user-attachments/assets/994ade29-4339-4231-849a-680de9375d6d)

**To Create route tables**

Click Route Tables > Create route table
![image](https://github.com/user-attachments/assets/0717e4af-0655-4f5d-9dc6-96179ff413ff)

Create the route table as shown below, then click "Create route table"
![image](https://github.com/user-attachments/assets/f1f0b381-f687-4747-a395-c1e86c24ec64)

Repeat the process, but now naming the table "PrivateRouteTable" instead
![image](https://github.com/user-attachments/assets/e62b4b31-d34a-4112-aeb4-343533ee912a)

To associate the Public subnet to the public table, select the box with the Public Table, then click Actions > Edit subnet associations
![image](https://github.com/user-attachments/assets/7cc5d63a-55e5-4732-9395-eafa309a97ac)

Then select PublicSubnet, then click "Save association"
![image](https://github.com/user-attachments/assets/47d48f0a-1420-46b0-9313-09d22267473d)

Do the same to the Private Route table and the Private Subnet
![image](https://github.com/user-attachments/assets/291550df-a2f0-4ad9-aa67-b65cb698b256)

**To edit traffic rules in the PublicRouteTable** 

In the PublicRouteTable page, click Routes > Edit Routes
![image](https://github.com/user-attachments/assets/c358c515-9c32-4685-a00a-7a8a7b921645)

Add a route and edit it to the following specifications, then click Save Changes
![image](https://github.com/user-attachments/assets/dcdfbf12-b19d-46b5-ba94-661570aad93e)

**To associate an EC2 instance On EC2 Dashboard**

For the public instance, create a free tier Ubuntu instance with the name "PublicInstance" with a keypair you have attached, with the following network configuration
![image](https://github.com/user-attachments/assets/0a592f37-e72e-42c1-b216-289ca01f3c94)

Repeat the creation process with the same exact options as above, except with the name "PrivateInstance" and with the following network configuration
![image](https://github.com/user-attachments/assets/21d81445-1f0b-490b-9dba-3c9ed5cf44a8)

**To make sure it works**

SSH into the public instance
![image](https://github.com/user-attachments/assets/4f6d3c7f-4ed2-48fd-ab1a-c4e9392b6b7e)

Exit, then scp the keypair with the following command:

`scp -i <keypairpath> <keypairpath> ubuntu@<publicIP>`

Then use `chmod 400 <keypairname>` in the system to assign the right permissions

## SUBMIT: Screenshot of New VPC Details
![image](https://github.com/user-attachments/assets/a0a613f3-c134-42a8-865e-cde050cb6c5c)

## SUBMIT: Screenshot of Subnet Details
![image](https://github.com/user-attachments/assets/1f68e3b5-2ca3-4627-b7c0-fcb0bd51f56c)
![image](https://github.com/user-attachments/assets/a6333309-87b4-4257-a98e-02a4162b0a3c)

## SUBMIT: Screenshot of New Routing Table Details
![image](https://github.com/user-attachments/assets/c02ee990-d4ea-4a6f-8ca0-191930a6ad53)
![image](https://github.com/user-attachments/assets/be4073e0-6f02-4c76-9bd3-05b5d97e5a80)

## SUBMIT: Screenshot of Pings from Private Instance (success to Public, Fail to Internet)
![image](https://github.com/user-attachments/assets/c9df9190-86e0-42bc-93fe-feed2d01d81d)

## SUBMIT: Screenshot of Pings from Public Instance (success to Private, Success to Internet)
![image](https://github.com/user-attachments/assets/82986427-201e-49cd-95bb-31b454c3b56b)
