
**What is drift detection in AWS CloudFormation Template **

AWS CloudFormation drift detection is a feature that allows you to detect and report configuration changes in your stack resources that were made outside of CloudFormation via the AWS Management Console, CLI, and SDKs. You can perform drift detection on an entire stack or an individual resource using the AWS CloudFormation console. Drift detection helps you to manage your stacks and ensure consistency in your resource configurations. You can also use a custom AWS Lambda function and Amazon CloudWatch to implement automatic drift remediation and return resources to compliance with the stack template.

Steps to Turn on Drift detection in CloudFormation Template
	Open the AWS CloudFormation console at https://console.aws.amazon.com/cloudformation.
	From the list of stacks, select the stack on which you want to perform drift detection.
	In the stack details pane, choose Stack actions, and then choose Detect drift.
	Wait until CloudFormation completes the drift detection operation.
	Review the drift detection results for the stack and its resources.

How Drift detection will work in AWS CloudFormation Template with examples. 
Drift detection in AWS CloudFormation helps you identify differences between the desired stack configuration defined in your CloudFormation template and the actual resources that have been provisioned. 
Here's a step-by-step example:
Create a simple S3 Bucket using CloudFormation Template
Filename : CF-Drift.yml
Code 

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration:
        Status: Enabled




Once the S3 bucket is created. Goto stacks > select the stack from the list. 
 

Then click on stack actions and select view drift results. Then click on Detect Stack Drift 
You will see that Drift status is IN_SYNC as no changes is made to stack. 
 
Also, if you go to S3 buckets you will notice two buckets are created. The bucket name starting with cf-templates will store the yml file version. Second is the actual bucket which got created with CloudFormation.  
 
Now we will make some changes to S3 bucket and check the drift results.
In yml code the bucket versioning is enabled. We will make the changes to bucket versioning and test the drift results. For testing, I suspended the bucket versioning by going to bucket properties. 
Now we will select the stack and click on drift detection to test our results. 
As you can see in below image Drift status is changed to DRIFTED. 
 
To check the details, select the logical ID and click on View drift details. 
 
You will see the below results. 
 

Thank you. Hope this is informative for you. 
