## NAME:SAMYUKTHA S
## REG.NO:212225040363


## EXPERIMENT 4

ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE
## Objective
To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

1. Software / Cloud Services Required
AWS Account 
Microsoft Azure Account 
Web Browser 
Internet Connection
Cloud Services Used
Cloud Platform	Storage Service
AWS	Amazon S3
Microsoft Azure	Azure Blob Storage
## PART A — AWS S3 STORAGE ASSESSMENT
## Step 1: Login to AWS
1.Open the AWS Management Console. 
2.Sign in using your AWS account. 
3.Search for S3. 
4.Select Amazon S3. 

## Step 2: Select the S3 Bucket
1.Click Buckets. 
2.Select the S3 bucket created in the previous experiment. 
3.Record: 
oBucket name 
oAWS Region 
oNumber/type of objects 
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/964eb88d-5fbc-4d0a-bf62-d351945d1fd2" />

## Step 3: Check Block Public Access
1.Open the S3 bucket. 
2.Select Permissions. 
3.Locate Block public access (bucket settings). 
4.Check Block all public access. 
Record:
ON → Secure configuration 
OFF → Potential public-access risk 
Screenshot: 
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/259d507e-6f50-4c3e-9701-7c1cd4306bc0" />

## Step 4: Check Bucket Versioning
1.Select the Properties tab. 
2.Locate Bucket Versioning. 
3.Record whether it is: 
oEnabled 
oDisabled 
Security purpose
Versioning helps recover previous versions of objects after accidental deletion or modification.
Screenshot:
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/3ab6b33b-eac7-413d-bf9a-f4b956f4d4b8" />


## Step 5: Check Default Encryption
1.Stay in the Properties tab. 
2.Locate Default encryption. 
3.Record the encryption type. 
Possible configurations include:
SSE-S3 
SSE-KMS 
DSSE-KMS 
Security purpose
Encryption protects stored data from unauthorized disclosure.
Screenshot: 
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/b8a7a3ab-dc8b-4c77-90eb-ab6833197c3d" />


## Step 6: Check Bucket Policy
1.Select Permissions. 
2.Locate Bucket policy. 
3.Check whether a bucket policy exists. 
Record:
Policy exists 
No policy 
Note
A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.
Screenshot: 
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/16f4dc51-988d-4f42-bf26-78a2e9be60b9" />

## Step 7: Check Object Ownership and ACL
1.In Permissions, locate Object Ownership. 
2.Record the current configuration. 
A common secure configuration is:
Bucket owner enforced
This means:
ACLs are disabled. 
Objects are owned by the bucket owner. 
Access is controlled using policies. 
Screenshot:
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/3f28a89c-7507-4e73-93e5-d5304590345a" />

## Step 8: Check Server Access Logging
1.Go to Properties. 
2.Locate Server access logging. 
3.Record whether it is: 
oEnabled 
oDisabled 
Security purpose
Logging helps investigate suspicious or unauthorized access to the bucket.
Screenshot: 
<img width="1920" height="1080" alt="Screenshot (250)" src="https://github.com/user-attachments/assets/ea001c4e-67f2-4134-b28d-30018103e633" />


## RESULT
The storage assets in AWS S3 and Microsoft Azure Blob Storage were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
