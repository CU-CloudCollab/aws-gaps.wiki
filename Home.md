## Purpose

The ``aws-gaps`` repository is a collaborative effort to identify and document known gaps and challenges that may be encountered when using Amazon Web Services. Members of the Cornell community can share their approaches and solutions via [Issues](https://github.com/CU-CloudCollab/aws-gaps/issues).

It is the intent of the *CIT Cloudification AWS Technical Pilot - Cloud Library Working Group* to foster technical collaboration and problem solving across the IT@Cornell community. The end product is to identify issues and how we went above solving them for the benefit of all.

As the AWS landscape evolves rapidly, new approaches, solutions, and services may narrow and resolve gaps. 


## Use

Gaps are recorded and categoried as [issues](https://github.com/CU-CloudCollab/aws-gaps/issues) on this repository.

* When you encounter a "gap", review the issue list to see if someone else has already encountered the issue. Be sure to check for Closed issues.
* Create an issue with a simple title describing the gap.
* Label issues with the relevant AWS service name, ex. ``RDS``, ``IAM``, ``ELB``, ``EC2``, etc.
* Add comments with more details, possible solutions, and community resources.
* Use common practices to "upvote" issues, ex. +1/-1 comments.
* If you are working on a solution, grab the issue and assign it to yourself.
* If you are sharing code, always use a separate repository. Choose whatever language is appropriate.
* To prevent solutions from being buried, document closed gaps on the Wiki.


## Closed Gaps
 
### Automate Growing RootEBS Volume of EC2 Instance

Functional Ruby code to do this for linux EC@ instances is available at https://github.com/CU-CloudCollab/ebs-expand-root-vol. Testing and development of the solution was performed mainly using the Amazon linux AMI, but limited testing suggests that the solution works for other linux AMIs (RedHat, Centos, Ubunutu).

### Highly Available NAT
AWS launched the "NAT Gateway" (VPC) in December 2015. 

### DynamoDB Backups

There is a solution available at https://github.com/CU-CloudCollab/aws-examples/tree/master/lambda/dynamodb-backup.  The read me file goes into detail on how to install the lambda function.  There is also a blog [post](http://blogs.cornell.edu/cloudification/2016/01/26/backing-up-dynamodb/) that outlines how the backup process works. Included in the repository is an example script for restoring a table, this can be used to restore the data to a separate table name.

### Using the API to Start/Stop instances

In the example library you will find a ruby script that does this: https://github.com/CU-CloudCollab/aws-examples/blob/master/aws-ruby-sdk/ec2/ec2_start_stop.rb.

### Auto Patching

Keeping ec2 machines patched and up to date can be a real pain but is necessary to running a secure environment.  There are various strategies to automatically patch machines one such example can be found here: https://github.com/CU-CloudCollab/aws-examples/blob/master/aws-ruby-sdk/ec2/auto_patch.rb.  For a more detailed look at this approach check out our blog [post](http://blogs.cornell.edu/cloudification/2016/03/18/automatic-os-patching/).

### Update DNS for variable IP upon boot

Problem: Often non-production instances will be stopped and started each night. If these instances are not attached to an EIP and not behind an ELB but do receive public IP, the public IP will change upon boot orphaning any DNS records.

Solution: Detailed in [CU-CloudCollab/lambda-cnamer](https://github.com/CU-CloudCollab/lambda-cnamer)

In brief: CloudWatch Event Rule triggers a NodeJS Lambda Function when any EC2 instance enters the 'Running' state. The Lambda function executes with an IAM Role that gives it access to describe EC2 instance to fetch the public DNS, read/update a DynamoDB Table to get the CNAME for instance, and then finally upserts a R53 CNAME for the matching hosted zone.

### Update AMI for Auto Scaling Group

Problem: Launch configurations cannot be updated with a new AMI.  Instead, a new launch configuration must be created for the new AMI which can then associated with an auto scaling group.  A helpful option is available in the web interface to "Copy" launch configurations, however this is not available in the API and, as such, cannot be incorporated into deployment scripts.

Solution: Ruby CLI script to copy the launch configuration for a given auto scaling group and update with a specified AMI is available here: https://github.com/CU-CloudCollab/asg-ami-update 

### Set edge NACLs in all regions

Per best practices (http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_ACLs.html) the edge NACLs for a VPC should be limited. It is important to but this in place for all regions. Below is a basic setup would works for CU.

    100 ALL Traffic ALL ALL 10.0.0.0/8 ALLOW
    200 ALL Traffic ALL ALL 128.84.0.0/16 ALLOW
    300 ALL Traffic ALL ALL 128.253.0.0/16 ALLOW
    400 ALL Traffic ALL ALL 132.236.0.0/16 ALLOW
    500 HTTP(80) TCP(6) 80 0.0.0.0/0 ALLOW
    600 HTTPS(443) TCP(6) 443 0.0.0.0/0 ALLOW
    700 Custom TCP Rule TCP (6) 1024-655350.0.0.0/0 ALLOW
    *ALL Traffic ALL ALL 0.0.0.0/0 DENY

The solution can be found [here](https://github.com/CU-CloudCollab/aws-examples/blob/master/aws-ruby-sdk/vpc/nacls.rb)

### Find latest EBS snapshot and Restore EBS snapshot

Problem: No automated way to find the latest EBS snapshot(by date) and restore to the volume.

Solution: Ruby script the combines both gaps is available here: https://github.com/CU-CloudCollab/ebs-restore 

### Enable AWS ConfigService in all regions

It's best practice to log resource changes in every AWS region. The following Ruby script will enable that by creating a global S3 bucket and an SNS topic in each region that will have configuration changes delivered to them.

The solution is [here](https://github.com/CU-CloudCollab/aws-configservice-setup).

### Manage EC2 instance lifecycles with tags and Lambda

The [aws-manage-lifecycles](https://github.com/CU-CloudCollab/aws-manage-lifecycles) repo contains Node.js functionality to manage lifecycles of AWS EC2 instances using policies specified in tags. Supplemental scripts create and upload the code into AWS Lambda and schedule it to run hourly.

The idea is to create one Lambda function in your AWS account that runs at 5 minutes after each hour and scans instances tagged with a lifecycle-policy. When it finds such instances it takes action to implement the policy. E.g., starting instances to fulfill a daily (or weekday) on/off cycle.

### Automatic tagging

Issue: https://github.com/CU-CloudCollab/aws-gaps/issues/6

The [aws-autotag](https://github.com/CU-CloudCollab/aws-autotag) repo contains a CloudFormation template to create example Lambda function to tag EC2 resources.

### IAM Key Rotation

It is best practice to rotate your IAM credentials every 90 days.  A simple way to do this is to go through your AWS profiles and create a new key pair, test that key pair and then write it out to the default AWS credentials file.  There is an example script here: https://github.com/CU-CloudCollab/aws-examples/blob/master/aws-ruby-sdk/iam/rotate-keys.rb.