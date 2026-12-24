# Day-23 Cloud AWS

## Overview

This lab focuses on AWS Identity and Access Management (IAM), Role Switching, Amazon S3, and AWS Lambda.

The objective was to explore how IAM permissions and trust relationships can allow a temporary user to assume different IAM roles and access additional AWS resources.

During this exercise, I started with a temporary IAM user, identified an available `sts:AssumeRole` permission, switched to an Auditor role, accessed an S3 bucket, retrieved the required access code, and discovered another IAM role.

I then switched to the Ops role and used its Lambda permissions to invoke the `PowerPlantUnlock` function. After providing the correct access code, the Power Plant components were successfully unlocked.

## Learning Objectives

- Understand AWS IAM users and IAM roles.
- Learn how `sts:AssumeRole` works.
- Understand IAM permission policies and trust policies.
- Explore AWS role switching.
- Learn the basics of Amazon S3 buckets and objects.
- Understand AWS Lambda and serverless computing.
- Identify how excessive permissions and weak access controls can create security risks.
- Practice moving between IAM roles in a controlled cloud environment.

## 1. AWS IAM (Identity and Access Management)

AWS IAM is a service used to manage identities and permissions within an AWS account.

It controls who can access AWS resources and what actions they are allowed to perform.

### IAM User

An IAM user represents an identity within an AWS account.

Permissions can be assigned directly to a user or inherited through group membership.

### IAM Role

An IAM role is an identity with a specific set of permissions. Unlike an IAM user, it does not have its own permanent password.

A trusted user, role, or AWS service can temporarily assume a role and use its permissions.

### IAM User vs IAM Role

| IAM User | IAM Role |
|---|---|
| Represents an AWS identity | Represents an assumable identity |
| Can have long-term credentials | Uses temporary sessions |
| Can receive directly attached policies | Has permissions associated with the role |
| Can assume a role if authorized | Requires a trusted principal |

## 2. Understanding sts:AssumeRole

`sts:AssumeRole` is an AWS Security Token Service (STS) permission.

It allows an authorized identity to assume an IAM role and receive temporary security credentials.

However, two conditions must be satisfied:

1. The requesting identity must have permission to call `sts:AssumeRole`.
2. The target role's trust policy must allow that identity to assume the role.

### Permission Policy vs Trust Policy

| Policy Type | Purpose |
|---|---|
| Permission Policy | Defines what actions an identity can perform. |
| Trust Policy | Defines which identities can assume a role. |

Both are important for secure AWS role access.

## 3. Identifying the Initial Role

I opened the IAM service in the AWS Management Console and selected **IAM Users**.

I located the provided temporary user and opened its Permissions tab.

After expanding the attached lab policy, I identified the following permission:

```text
sts:AssumeRole
```

The policy allowed the temporary user to assume a specific IAM role.

I recorded the role name for the next step.

## 4. Inspecting the Role

Next, I navigated to the IAM Roles section and searched for the role identified in the previous step.

I inspected two important sections:

### Permissions Tab

The Permissions tab showed the actions that the role was allowed to perform.

The first role provided the permissions needed to access a specific Amazon S3 bucket.

### Trust Relationships Tab

The Trust Relationships tab showed which identities were trusted to assume the role.

The temporary user matched the trusted principal configured in the role's trust policy.

This confirmed that the role could be assumed by the provided user.

## 5. Switching to the Auditor Role

I opened the AWS account menu in the top-right corner and selected **Switch Role**.

I entered:

- AWS Account ID
- The discovered role name

After confirming the information, I successfully switched to the Auditor role.

The active AWS permissions were now associated with the assumed role rather than the original user's permissions.

## 6. Exploring Amazon S3

Amazon S3 (Simple Storage Service) is an object storage service provided by AWS.

It stores data as objects inside buckets.

- Bucket: A container for storing objects.
- Object: A file or piece of data stored inside a bucket.

After assuming the Auditor role, I opened the S3 service and accessed the available bucket.

I explored its contents and identified two important files:

### password.txt

This file contained the access code required by the Power Plant Lambda function.

### ops-access.txt

This file contained the name of another IAM role that could be used in the next stage.

I recorded the required information for the remaining steps.

## 7. Discovering the Ops Role

After reviewing `ops-access.txt`, I returned to the IAM service.

I searched for the newly discovered role and inspected its permissions.

The second role provided the permissions required to work with the AWS Lambda service.

I also reviewed its trust relationship and confirmed the configured role access.

## 8. Switching to the Ops Role

I used the AWS Console's **Switch Role** option again.

This time, I entered the AWS Account ID and the role name discovered in `ops-access.txt`.

After switching successfully, I was operating with the Ops role's permissions.

The Ops role provided access to the next stage of the lab.

## 9. Exploring AWS Lambda

AWS Lambda is a serverless computing service that allows users to execute code without managing servers.

In this lab, I opened the Lambda service and selected the following function:

```text
PowerPlantUnlock
```

I navigated to the Code tab and selected the **Test** option.

Then, I created a new test event to examine how the function behaved.

### First Test – Without an Access Code

I created an empty test event and invoked the function.

The function returned an access-denied response.

Example output:

```json
{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked."
}
```

This showed that the Lambda function was executing correctly but required a valid access code.

## 10. Unlocking the Power Plant

I returned to the access code collected from `password.txt` in the S3 bucket.

I updated the Lambda test event with the required input:

```json
{
  "password": "YOUR_ACCESS_CODE"
}
```

I replaced `YOUR_ACCESS_CODE` with the actual value from the lab file.

After saving the event, I invoked the Lambda function again.

### Successful Output

The function returned:

```json
{
  "status": "ACCESS GRANTED",
  "components": [
    "Reactor Core - UNLOCKED",
    "Cooling System - UNLOCKED",
    "Turbine Control - UNLOCKED",
    "Main Gate - UNLOCKED",
    "Security Doors - UNLOCKED"
  ],
  "flag": "[REDACTED]"
}
```

The successful response confirmed that all Power Plant components had been unlocked.

The actual flag is intentionally not included in this public write-up.

## 11. Attack Flow

The practical exercise followed this sequence:

```text
Temporary IAM User
        |
        v
Identify sts:AssumeRole Permission
        |
        v
Inspect Role Permissions and Trust Policy
        |
        v
Switch to Auditor Role
        |
        v
Access Amazon S3 Bucket
        |
        v
Retrieve password.txt and ops-access.txt
        |
        v
Discover the Ops Role
        |
        v
Switch to Ops Role
        |
        v
Access PowerPlantUnlock Lambda
        |
        v
Provide the Required Access Code
        |
        v
Invoke Lambda Function
        |
        v
Power Plant Successfully Unlocked
```

## 12. Security Lessons and Prevention

This exercise demonstrated how IAM role configurations and resource permissions can affect cloud security.

Important security recommendations include:

### 1. Apply the Principle of Least Privilege

Users and roles should receive only the permissions required for their responsibilities.

### 2. Secure IAM Trust Policies

Trust relationships should allow only approved identities to assume a role.

### 3. Protect Sensitive Information

Passwords and access codes should not be stored in unnecessarily accessible S3 objects.

AWS Secrets Manager or Systems Manager Parameter Store can be used for managing sensitive values.

### 4. Review IAM Permissions Regularly

Organizations should regularly audit users, roles, attached policies, and role-assumption permissions.

### 5. Secure Lambda Functions

Lambda functions should validate their input and enforce appropriate authorization checks.

### 6. Monitor AWS Activities

AWS CloudTrail can help monitor activities such as role assumptions and important API calls.

## 13. Key Takeaways

Through this practical exercise, I learned:

- How AWS IAM manages users, roles, and permissions.
- The difference between IAM users and IAM roles.
- How `sts:AssumeRole` enables temporary role access.
- Why permission policies and trust policies are both important.
- How to switch between IAM roles using the AWS Console.
- How to access objects inside an S3 bucket.
- How AWS Lambda functions execute using test events.
- How weak access configurations can create opportunities for privilege escalation.
- Why least privilege and secure credential management are essential for cloud security.

## Conclusion

This lab provided practical experience with AWS IAM, role switching, Amazon S3, and AWS Lambda.

I started with a temporary IAM user and identified an available role-assumption permission. By inspecting the role's permissions and trust relationship, I was able to switch to the Auditor role and access the required S3 bucket.

The information stored in the bucket helped me identify another role and retrieve the access code required by the Lambda function.

Finally, I switched to the Ops role, invoked the `PowerPlantUnlock` function, and successfully unlocked all Power Plant components.

**Key Learning:** Proper IAM permissions, secure trust relationships, and careful management of cloud resources are essential for protecting AWS environments.

