INSTRUCTIONS

### Part 1: Accessing CloudTrail

Log into Full AWS account

Search CloudTrail, and See a recent `Console Login` Event

![image](https://github.com/user-attachments/assets/3002634a-f696-4e04-9103-64c3f7746855)

Click on the Event to expand it, revealing details

![image](https://github.com/user-attachments/assets/ca233ef7-3de9-4151-a3cc-c0b3075a0a94)

Back to the Tab `Event History`, hitting the "Clear Filters" button, more events are shown

### Part 2: Create your first Trail

In the dashboard, click "Create Trail"

![image](https://github.com/user-attachments/assets/6c0cd700-bb82-4326-9056-12eac397a234)

Create the trail attributes to these specifications

![image](https://github.com/user-attachments/assets/58bbc2e7-2969-4b09-8466-1b7d4e5b5e2b)

Then click "Next"

![image](https://github.com/user-attachments/assets/6f489988-3d8d-4ed8-8d83-fe12128e1335)

Keep Log events at default, click "Next"

![image](https://github.com/user-attachments/assets/3f403974-31ff-4562-865d-ae5ce0181b34)

Then click "Create Trail"

![image](https://github.com/user-attachments/assets/c2ecb0e7-2ce8-4aae-b054-37c71131f427)

### Step 3: View Log Files

On the new trail you created, go to the s3 bucket that was created. Navigate to the following path:

`AWSLogs/ID/CloudTrail/region/year/month/day`

![image](https://github.com/user-attachments/assets/23e907a0-bf03-4ca9-a3a7-fe8fc3116c64)

Click on a file shown, and download it. Take a screenshot of the log on your workstation

![image](https://github.com/user-attachments/assets/2b90bb9a-dda5-404c-a546-bf0a6cfca77c)

## Deliverable 1: Screenshot of a log entry

![image](https://github.com/user-attachments/assets/589d02dd-6e8d-45ce-aa7d-8ed4091172e7)

### Step 4: Sending CloudTrail to CloudWatch for viewing in Console

Go back to your trail `Cloudtrail > Trails > YourNameofTrail`

Click the "edit" on the Cloudwatch part of your trail

![image](https://github.com/user-attachments/assets/ff631c87-0f6c-4fa8-bb6b-d821dfe210c7)

Edit the cloudwatch section to the following specifications, then hit "Save Changes"

![image](https://github.com/user-attachments/assets/d2033f96-ac3d-468e-ae8c-7c7a6691071a)

In CloudWatch > Logs > Log Groups, you should see your logs from your trail

## Deliverable 2: Screenshot of CloudTrail logs in CloudWatch

![image](https://github.com/user-attachments/assets/e0240563-a8f9-4e8a-ab47-cd5d1825b7cb)

### Step 5: Logging Data Events

Create a new S3 bucket with the following configuration

![image](https://github.com/user-attachments/assets/b11b9bec-c293-4740-a60d-a28a3011775e)

Other default options are fine, click "Create Bucket"

Wait until the CloudTrail sees the new bucket (up to 30min)

Then create a new CloudTrail like before, but with the following configuration

![image](https://github.com/user-attachments/assets/0916cba6-d9a9-4367-92fa-7288d2f8a465)

![image](https://github.com/user-attachments/assets/69bbc6bc-0177-4595-9703-ff9c4240456c)

Click "Next"

![image](https://github.com/user-attachments/assets/0df09aca-3d9a-4544-96ba-a12bd7365bec)

![image](https://github.com/user-attachments/assets/d8137caf-69ed-4935-a864-1187fbf37ebc)

Click "Create Trail"

In the s3 bucket that we created (this one is starting with tm7even), upload files, and submit Cloudwatch `PutObject` logs from your Trail

## Deliverable 3: Screenshot of Cloudwatch `PutObject` logs from Trail

![image](https://github.com/user-attachments/assets/9bb12fe9-4289-41bc-b018-f52b96ea789a)
