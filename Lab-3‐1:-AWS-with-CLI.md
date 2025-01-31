## Screenshot of aws --version output
![image](https://github.com/user-attachments/assets/172aefe7-232a-4956-afd3-bc7ce0cfd3b3)

## Screenshot showing that the Instance was started (Instance ID and Launch Time included)
![image](https://github.com/user-attachments/assets/bdd7d0f2-1b21-4399-9465-5f904ae7088a)

## Screenshot of running the "date" and "uname -a" commands on your instance
![image](https://github.com/user-attachments/assets/e7f158c3-2250-4f23-9728-f02c5315e12c)

## From the AWS Console - EC2 - Instances - Screenshot showing the terminated instance (you may need to refresh if it still shows running)
![image](https://github.com/user-attachments/assets/bc2c2f6d-417a-4f4f-82a2-02d9edc0060f)

### Notes

To terminate instances by instance ID

* `aws ec2 terminate-instances --instance-ids <instance id to be deleted>`

To Launch Instances

* `aws ec2 run-instances --image-id <ami ID of instance type to create> --count 1 --instance-type <typically t2.micro, but can be changed> --key-name <key name as displayed on ec2 key pairs> --security-groups <security group name as displayed on ec2 security groups> --region <typically us-east-1, but can be changed to local region>`

In order to use AWS CLI

* In any learner lab, go to AWS Details > AWS CLI > Show
* Copy this into the file `%USERPROFILE%\.aws\credentials`
* Put the following into `%USERPROFIL%\.aws\config`
    * ``[default] > > region = us-east-1``





