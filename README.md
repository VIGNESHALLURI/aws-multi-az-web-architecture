# AWS Multi-AZ Web Architecture (ap-south-2)

## Project
Built and tested a Multi-AZ web application setup in the AWS Hyderabad (ap-south-2) region to practice fault-tolerant networking, load balancing, auto scaling, configuration management, and activity auditing.

## AWS Services Used
* Amazon VPC (custom VPC, public and private subnets across multiple Availability Zones, NAT Gateway, route tables, and security groups)
* Amazon EC2 (instances running the web tier behind an Application Load Balancer)
* Elastic Load Balancing — Application Load Balancer (distributing HTTP traffic across targets and running health checks)
* Amazon EC2 Auto Scaling (maintaining instance count across Availability Zones)
* AWS Systems Manager — Parameter Store (storing application configuration parameters)
* AWS IAM (least-privilege role for EC2 instances)
* Amazon S3 (object storage for assets/backups)
* AWS CloudTrail (recording account and API activity trails)

## Tools Used
* AWS Management Console
* Linux shell / CLI commands
* Git and GitHub (for repository hosting, documentation, and proof screenshots)
* Windows Snipping Tool / File Explorer (for capturing and organizing verification screenshots)

## What I Did
* Created a custom VPC spanning multiple Availability Zones with public and private subnets and routing for outbound traffic through a NAT Gateway.
* Configured security groups so traffic flows properly between the load balancer and EC2 instances while keeping access restricted.
* Set up an IAM role for EC2 and stored configuration values in SSM Parameter Store instead of hardcoding them.
* Created an Application Load Balancer and Auto Scaling Group to serve the web application across Availability Zones.
* Enabled a CloudTrail trail to capture API and resource events, and captured screenshots of each step for verification.

## Testing
* Checked target health on the Application Load Balancer to confirm instances passed health checks.
* Opened the live Application Load Balancer DNS endpoint in a browser to verify the web page loaded.
* Tested scaling/instance behavior with the Auto Scaling Group and verified configuration retrieval and CloudTrail event recording.

## Result
The web application was reachable through the Application Load Balancer across Availability Zones, configuration and IAM permissions were wired up cleanly, and CloudTrail recorded activity as expected. Proof screenshots from each stage are stored in `screenshots/` (`01-cloudtrail-trail.png` through `08-live-alb-app.png`).

## Outcomes/Benefits
* Gained hands-on experience connecting VPC networking, ALB health checks, and Auto Scaling into a working Multi-AZ flow rather than isolated services.
* Practiced safer configuration and permission handling using IAM roles and SSM Parameter Store.
* Built a clear, verifiable set of screenshots and notes that show how the architecture was set up and tested.
