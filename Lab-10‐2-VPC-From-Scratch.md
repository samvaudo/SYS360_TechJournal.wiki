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


## SUBMIT: Screenshot of New VPC Details

## SUBMIT: Screenshot of Subnet Details

## SUBMIT: Screenshot of New Routing Table Details

## SUBMIT: Screenshot of Pings from Private Instance (success to Public, Fail to Internet)

## SUBMIT: Screenshot of Pings from Public Instance (success to Private, Success to Internet)
