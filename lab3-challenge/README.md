# Lab 3 Challenge — Secure S3 Bucket Setup

## Student Information

| Item | Details |
|---|---|
| Name | Vicheth Sokhsedtha |
| Student ID | e20221549 |
| AWS Account ID | 865052398182 |
| Bucket Name | `clab-datastore-865052398182` |
| Region | `us-east-1` (US East, N. Virginia) |

---

## Task 1 — Bucket Creation and Folder Structure

Created a general-purpose S3 bucket and organized the objects by access level:

- Public content: `public/index.html`
- Private content: `private-test.txt`

![S3 bucket creation and folder structure](images/01-bucket.png)

---

## Task 2 — Object Ownership

Enabled **Bucket owner enforced**, which disables ACLs and ensures that access is controlled through IAM and bucket policies.

![S3 object ownership configuration](images/02-object-ownership.png)

---

## Task 3 — Selective Public Access

Updated the bucket settings and block-public-access configuration, then added a least-privilege policy that allows public reads only from:

```text
arn:aws:s3:::clab-datastore-865052398182/public/*
```

### 3A — Bucket Policy

![Bucket policy editor](images/03a-bucket-policy.png)

### 3B — Public Object Test

**Object URL**

```text
https://clab-datastore-865052398182.s3.us-east-1.amazonaws.com/public/index.html
```

✅ The object is accessible anonymously and renders successfully in a browser.

![Public object access - browser view](images/03b-public-object1.png)

![Public object access - object URL](images/03b-public-object2.png)

### 3C — Private Object Test

**Object URL**

```text
https://clab-datastore-865052398182.s3.us-east-1.amazonaws.com/private-test.txt
```

🔒 The object returns `AccessDenied`, confirming that objects outside `public/` remain private.

![Private object access denied](images/03c-private-object.png)

---

## Task 4 — Bucket Versioning

Enabled S3 **Bucket Versioning** to preserve previous versions of objects and reduce the risk of accidental overwrites or deletions.

![S3 bucket versioning configuration](images/04-versioning.png)

---

## Task 5 — Lifecycle Policy

Created a lifecycle rule named `transition-noncurrent-to-standard-ia` for all bucket objects.

| Setting | Value |
|---|---|
| Transition | S3 Standard-IA |
| Timing | 30 days after an object becomes noncurrent |
| Scope | All objects in the bucket |

![S3 lifecycle policy configuration](images/05-lifecycle.png)

---

## Cleanup

After capturing all verification screenshots:

- Deleted all current and noncurrent object versions.
- Deleted the S3 bucket.