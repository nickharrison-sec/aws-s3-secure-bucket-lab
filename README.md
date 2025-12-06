# 🛡️ Securing Data in an AWS S3 Bucket  
*A beginner-friendly cloud security project demonstrating encryption, access control, policy enforcement, and logging.*

## 📌 Overview
This project demonstrates how to securely configure an Amazon S3 bucket following AWS security best practices.  
I walk through creating an S3 bucket, enforcing encryption, configuring bucket policies, implementing least-privilege IAM access, and enabling access logging to a dedicated bucket.

Misconfigured S3 buckets are one of the most common causes of data leaks.  
This lab shows how to harden S3 against those risks.

---

## 🎯 Objectives
- Create and secure a private S3 bucket  
- Enforce server-side encryption at rest (SSE-S3)  
- Block insecure (HTTP) access using a bucket policy  
- Implement least-privilege IAM permissions  
- Enable S3 access logging to a separate bucket  
- Verify authorized vs. unauthorized access behavior  

---

## 🧰 Tools & AWS Services Used
- **AWS S3**
- **AWS IAM**
- **S3 Server Access Logs**
- **AWS Console**
- *(Optional)* AWS CLI

---

## 🏗️ Architecture Diagram
[User / IAM Role]
|
[Bucket Policy + IAM Policy Enforcement]
|
[Secure S3 Bucket]
|
[Access Logs] ---> [Separate S3 Log Bucket]

yaml
Copy code

---

## 🚀 Step-by-Step Implementation

### **1️⃣ Create a Private S3 Bucket**
- Created bucket: `nick-secure-bucket-lab`
- Block Public Access: **Enabled (all options ON)**
- Uploaded test object: `hello-world.txt`

**Result:** Bucket is private and cannot be accessed anonymously.

---

### **2️⃣ Enable Default Encryption (SSE-S3)**
Path: *Bucket → Properties → Default Encryption*

Configured:
- **Server-side encryption with Amazon S3 managed keys (SSE-S3)**

**Why:**  
Ensures all objects are encrypted at rest automatically without managing keys.

---

### **3️⃣ Enforce HTTPS-Only Access with Bucket Policy**

Added this policy to deny any request that is not using TLS (HTTPS):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::nick-secure-bucket-lab",
        "arn:aws:s3:::nick-secure-bucket-lab/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
Result:
All HTTP access attempts are blocked; only HTTPS is allowed.

4️⃣ Create a Least-Privilege IAM User
Created IAM user: s3-data-reader

Attached custom policy:

json
Copy code
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::nick-secure-bucket-lab",
        "arn:aws:s3:::nick-secure-bucket-lab/*"
      ]
    }
  ]
}
Result:
IAM user can only read objects from this specific bucket.
They cannot upload, delete, or modify anything — demonstrating least privilege.

5️⃣ Enable S3 Server Access Logging
Created a dedicated log bucket:

nick-secure-bucket-lab-logs

Enabled:

Server Access Logging on the main bucket

Destination: the log bucket

Reason:
To capture all access events (successful or denied) for auditing and incident investigation.

6️⃣ Validate Security Controls
✔️ Anonymous Access Test
Tried opening the object URL in a browser:

Expected response:

php-template
Copy code
<Code>AccessDenied</Code>
<Message>Access Denied</Message>
Result: Bucket is not public — correct behavior.

✔️ IAM User Access Test
Using AWS CLI:

List objects:

bash
Copy code
aws s3 ls s3://nick-secure-bucket-lab --profile s3reader
Attempt unauthorized delete:

bash
Copy code
aws s3 rm s3://nick-secure-bucket-lab/hello-world.txt --profile s3reader
Expected: AccessDenied

Result: IAM least-privilege configuration works correctly.

🔍 Key Security Learnings
Public S3 buckets are a major cause of cloud data breaches — blocking public access should always be default.

SSE-S3 provides effortless encryption at rest without managing keys.

Bucket policies can enforce global controls such as HTTPS-only access.

IAM policies should always follow the Principle of Least Privilege.

Logging is critical for detecting unauthorized access and investigating incidents.

🚀 Potential Future Improvements
Rebuild this environment using Terraform (Infrastructure as Code)

Replace SSE-S3 with SSE-KMS for customer-managed encryption keys

Add AWS Config rules to detect insecure S3 configurations

Integrate GuardDuty to monitor suspicious S3 activity

📝 Status
Project: Completed
Skills Demonstrated:
✔️ Cloud Security
✔️ IAM
✔️ Encryption
✔️ Bucket Policies
✔️ Logging & Monitoring
✔️ Secure Architecture
