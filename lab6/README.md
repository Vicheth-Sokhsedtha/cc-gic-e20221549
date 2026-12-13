# Cloud Lab 6 — Processing Amazon S3 Events Using AWS Lambda

**Name:** Vicheth Sokhsedtha

**ID:** e20221549

## Overview
Built an event-driven pipeline in **US East (N. Virginia) (`us-east-1`)** using Amazon S3, AWS Lambda (`educative-lambda-function`), IAM (`LabRole`), and Amazon CloudWatch Logs. Uploading a file (`PUT`) to the S3 bucket triggers the Lambda function, which moves the object into a folder named after its lowercase file extension and logs file counts per folder to CloudWatch.

## Architecture & Workflow
1. **S3 Bucket (`my-bucket-<Account ID>`):** Created in `us-east-1` to store uploaded files.
2. **Lambda Function (`educative-lambda-function`):** Configured with Python 3.12, `x86_64`, and execution role `LabRole`. Copies the uploaded object to `<ext>/<filename>`, deletes the root object, counts objects per extension folder, and prints `We have <count> <ext> file(s).` to CloudWatch Logs.
3. **S3 Trigger:** Configured on `PUT` events only (with recursive invocation acknowledged) so copying objects into extension folders does not re-trigger the function.

## Verification & Screenshots

### Organized S3 Bucket
![S3 bucket organized into file-type folders](images/01-s3-organized.png)

### CloudWatch Logs Output
![CloudWatch log events showing file counts and timestamps](images/02-cloudwatch-logs.png)

## Cleanup
Deleted `educative-lambda-function` and emptied/deleted `my-bucket-<Account ID>` after capturing the required screenshots.