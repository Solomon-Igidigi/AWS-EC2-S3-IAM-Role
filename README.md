# AWS Project: Managing EC2 Access to S3 Using IAM Role-Based Permissions

## Overview

This project demonstrates how to securely grant an Amazon EC2 instance access to an Amazon S3 bucket using IAM Roles.

## Project Objective

The goal of this project was to:

* Create a private Amazon S3 bucket.
* Configure secure access to the bucket using IAM.
* Create an IAM role with least-privilege permissions.
* Attach the IAM role to an EC2 instance.
* Verify that the EC2 instance can upload and retrieve files from the S3 bucket.

## Architecture

```text
EC2 Instance (nautilus-ec2)
           │
           │ Assumes
           ▼
      IAM Role
   (nautilus-role)
           │
           │ Attached Policy
           ▼
Private S3 Bucket
(nautilus-s3-429163309141)
```

## AWS Services Used

* Amazon EC2
* Amazon S3
* AWS Identity and Access Management (IAM)
* AWS CLI
* AWS Management Console

## Implementation Steps

### Step 1: Configure SSH Access

A new SSH key pair was generated on the AWS client host.

The public key was added to the EC2 instance's authorized keys file to enable secure key-based authentication.

### Step 2: Create a Private S3 Bucket

Using the AWS Management Console:

1. Navigated to **Amazon S3**.
2. Selected **Create Bucket**.
3. Entered the bucket name:

```text
nautilus-s3-429163309141
```

4. Left the bucket as private.
5. Enabled the default Block Public Access settings.
6. Created the bucket successfully.

### Step 3: Create an IAM Policy

Using the IAM Console:

1. Navigated to **IAM → Policies**.
2. Created a custom policy.
3. Granted the following permissions:

* s3:ListBucket
* s3:GetObject
* s3:PutObject

4. Scoped the permissions to the specific S3 bucket only.

Policy permissions included:

```json
{
  "Action": [
    "s3:ListBucket",
    "s3:GetObject",
    "s3:PutObject"
  ]
}
```

This follows the Principle of Least Privilege by granting only the permissions required for the task.

### Step 4: Create an IAM Role

Using the IAM Console:

1. Navigated to **IAM → Roles**.
2. Selected **Create Role**.
3. Chose **AWS Service** as the trusted entity.
4. Selected **EC2** as the use case.
5. Attached the custom S3 policy created earlier.
6. Named the role:

```text
nautilus-role
```

7. Created the role successfully.

### Step 5: Attach Role to EC2 Instance

Using the EC2 Console:

1. Navigated to **EC2 Instances**.
2. Selected the instance:

```text
nautilus-ec2
```

3. Chose **Actions → Security → Modify IAM Role**.
4. Selected the role:

```text
nautilus-role
```

5. Saved the changes.

The EC2 instance automatically received temporary AWS credentials through the attached IAM role.

### Step 6: Verify S3 Access

Connected to the EC2 instance through SSH and created a test file.

Uploaded the file to the S3 bucket using:

```bash
aws s3 cp test.txt s3://nautilus-s3-429163309141/
```

Verified the upload by listing bucket contents:

```bash
aws s3 ls s3://nautilus-s3-429163309141/
```

The uploaded file was displayed successfully, confirming that the IAM role permissions were working as expected.

## Security Best Practices Applied

* Used IAM Roles instead of long-term access keys.
* Kept the S3 bucket private.
* Enabled Block Public Access settings.
* Implemented least-privilege access.
* Used temporary credentials automatically provided by AWS.

## Challenges and Learning Outcomes

During this project, I learned how IAM roles allow AWS services to securely access other AWS resources without exposing access keys.

Key concepts reinforced:

* Difference between IAM users and IAM roles.
* How EC2 instances assume IAM roles.
* S3 bucket security and access control.
* Principle of Least Privilege.
* Secure authentication using temporary credentials.

## Result

Successfully configured role-based access between an EC2 instance and a private Amazon S3 bucket. The EC2 instance was able to upload and list files in the bucket without using static AWS credentials, demonstrating a secure and scalable AWS access management approach.

