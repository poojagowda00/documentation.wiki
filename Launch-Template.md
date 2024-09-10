Creating a Launch Template specifying the configuration settings for the EC2 instances, such as the AMI, instance type, key pair, security groups, and other parameters. Launch Templates are more flexible and powerful than Launch Configurations.

EC2 Dashboard
Log in to your AWS Management Console.
In the AWS Management Console, go to the EC2 Dashboard.
Open Launch temple
Configure Launch Template Details : name, Amazon Machine Image, Instance Type, Key pair (login),  VPC and Subnet, Security Groups. 

Using the Launch Template to Launch an Instance or Auto Scaling Group

Launch an EC2 Instance:
On the Launch Templates page, select the launch template.
Click on "Actions" and then "Launch instance from template".
Choose the version of the template (if applicable) and review the instance details.
Click "Launch instance" to create a new EC2 instance using this template.

Create an Auto Scaling Group:
Use the Launch Template to create an Auto Scaling Group for automatic scaling of instances.
Navigate to Auto Scaling Groups on the left-hand menu.
Click on "Create Auto Scaling group" selecting the launch template you created.