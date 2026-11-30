# EC2 Access to a Private S3 Bucket Using an IAM Role

This project demonstrates how to grant an Amazon EC2 instance controlled access to a private Amazon S3 bucket without storing long-term AWS access keys on the instance.

> Completed as part of the KodeKloud 100 Days of AWS Challenge.

## Objectives

- Create a private S3 bucket with Block Public Access enabled.
- Define a least-privilege IAM policy for the required S3 operations.
- Create an IAM role trusted by the EC2 service.
- Attach the role to an EC2 instance.
- Use the AWS CLI from the instance to upload and list an object.

## Architecture

```mermaid
flowchart TD
    EC2[EC2 instance: nautilus-ec2] -->|Assumes role through instance profile| ROLE[IAM role: nautilus-role]
    ROLE --> POLICY[Custom least-privilege IAM policy]
    POLICY -->|List bucket and read/write objects| S3[Private S3 bucket]
    USER[Administrator] -->|Configure resources| AWS[AWS Management Console]
    AWS --> EC2
    AWS --> ROLE
    AWS --> S3
```

The EC2 instance receives temporary credentials through its attached IAM role. The application or AWS CLI can use those credentials through the instance metadata credential provider. No static access keys need to be placed on the instance.

## Services and components

| Component | Purpose |
|---|---|
| Amazon EC2 | Runs the client that accesses S3 |
| Amazon S3 | Stores the private test object |
| AWS IAM role | Defines an identity the EC2 service can assume |
| IAM policy | Limits which S3 actions and resources are permitted |
| EC2 instance profile | Makes the role available to the EC2 instance |
| AWS CLI | Tests access from the instance |
| AWS Management Console | Used to create and configure the resources |

## Implementation

### 1. Prepare SSH access

Generated an SSH key pair on the AWS client host and added the public key to the EC2 instance's `authorized_keys` file. This enabled key-based SSH access to the instance.

### 2. Create the private S3 bucket

Created the bucket `nautilus-s3-429163309141` in the S3 console.

- Kept the bucket private.
- Left S3 Block Public Access enabled.
- Did not configure public bucket access.

![S3 bucket creation](Screenshots/aws%20s3%20bucket%20creation.png)

### 3. Create a least-privilege IAM policy

Created a customer-managed IAM policy granting the operations required for the exercise:

- `s3:ListBucket` on the bucket resource.
- `s3:GetObject` and `s3:PutObject` on objects within the bucket.

The distinction between bucket-level and object-level resources matters. A policy for this use case follows this resource pattern (replace the example bucket name with the actual bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

The policy created for the exercise was scoped to the specific bucket rather than granting broad S3 access.

![Custom S3 IAM policy](Screenshots/aws%20s3%20iam%20policy.png)

### 4. Create an IAM role for EC2

Created the role `nautilus-role` with:

- **Trusted entity:** AWS service.
- **Use case:** EC2.
- **Permissions:** the custom S3 policy created in the previous step.

The EC2 trust relationship allows the EC2 service to assume the role on behalf of the instance.

![IAM role](Screenshots/aws%20s3%20role.png)

### 5. Attach the role to the EC2 instance

Selected the instance `nautilus-ec2` in the EC2 console and used **Actions → Security → Modify IAM role** to attach `nautilus-role`.

Once attached, the role's temporary credentials became available to processes running on the instance through the EC2 instance profile.

### 6. Verify access using the AWS CLI

Connected to the instance over SSH and created a test file. Uploaded it to the bucket:

```bash
aws s3 cp test.txt s3://nautilus-s3-429163309141/
```

Listed the bucket contents to verify the upload:

```bash
aws s3 ls s3://nautilus-s3-429163309141/
```

The object appeared in the listing, confirming that the instance could perform the permitted operation.

![AWS client upload command](Screenshots/aws%20s3%20upload%20aws%20client.png)

![Successful S3 upload](Screenshots/aws%20s3%20upload%20successfull.png)

## Security decisions

- **IAM role instead of access keys:** avoids storing long-lived credentials in scripts, files, or environment variables on the instance.
- **Private bucket:** keeps the data from being publicly accessible.
- **Block Public Access:** provides an additional guardrail against accidental public exposure.
- **Least privilege:** grants only the S3 actions needed for the task and scopes them to one bucket.
- **Temporary credentials:** credentials are supplied and rotated by AWS for the attached role.

## Troubleshooting guide

If the AWS CLI returns `AccessDenied` or the upload fails, check:

1. The correct IAM role is attached to the EC2 instance.
2. The role has the intended policy attached.
3. The policy uses the bucket ARN for `s3:ListBucket` and the object ARN pattern (`bucket-name/*`) for object actions.
4. The bucket name in the command matches the bucket named in the policy.
5. The AWS CLI is using the instance role credentials. You can inspect the caller identity with:

   ```bash
   aws sts get-caller-identity
   ```

6. No applicable bucket policy, permissions boundary, service control policy, or explicit deny is blocking the request.

## Possible production enhancements

- Add only additional permissions that the workload demonstrably needs, such as `s3:DeleteObject` if deletion is a real requirement.
- Enable S3 versioning and suitable lifecycle rules where appropriate.
- Consider server-side encryption and logging requirements for the data.
- Use CloudTrail to audit relevant API activity.
- Manage the IAM policy, role, instance profile, and bucket configuration as code with Terraform or AWS CloudFormation.

## Skills demonstrated

- AWS IAM roles and trust relationships
- Least-privilege IAM policy design
- Amazon S3 bucket and object permissions
- EC2 instance profiles and temporary credentials
- AWS CLI
- SSH and Linux command-line administration
- Cloud security fundamentals

## Key learning

The main lesson from this exercise is that an EC2 workload does not need permanent AWS access keys to access another AWS service. An IAM role provides temporary credentials, while the attached policy determines exactly which actions the workload is allowed to perform.
