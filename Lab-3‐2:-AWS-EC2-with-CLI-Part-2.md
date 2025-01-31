## Screenshot: Use the describe-instances command to just output the instance-ids  of running instances
![image](https://github.com/user-attachments/assets/94339928-1499-4cc5-be98-9b089907d361)

## Screenshot: Use the describe-instances command to just output the instance-ids and public IP address of running instances
![image](https://github.com/user-attachments/assets/2102b4db-1cc5-44c9-9f2b-513ef2eb1699)

## Screenshot:  Use the describe-instances command to just output the instance-ids and public IP address of only Windows,  running instances
![image](https://github.com/user-attachments/assets/66e0367e-dfb4-46f6-9f5a-1009be78d516)

## Screenshot: Connection to instance via RDP
![image](https://github.com/user-attachments/assets/eb82d13c-19cc-45f0-98fb-0f41f178ff87)

## Screenshot showing that the Instances are terminated
![image](https://github.com/user-attachments/assets/192858b1-2223-434d-9caa-ecd191b4b854)

### Notes

How to filter and query via `aws describe-instances`

* Filter
    * `aws ec2 describe-instances --filters Name=<variable name, like instance-id or instance-state-name>,Values=<what is being filtered by variables>, --output text`
    * Can implement multiple filters by putting `""` around the contents of each `Name/Values` pair

* Query
    * `aws ec2 describe-instances --query "Reservations[*].Instances[*].[<value to be displayed>]`
    * Can implement mutiple queries by putting a `,` next to each value to be displayed area
