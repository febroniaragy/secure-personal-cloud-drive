A serverless personal file-storage service on AWS. Users sign up, upload and download
files, share them through links that expire, and read an activity log of everything that
happened to their account. Each user has a private space with a storage quota, and every
uploaded file is scanned before it can be downloaded.

**Course:** Cloud Computing (SET 472) - Egyptian Chinese University, Software Engineering
**Region:** eu-north-1 (Stockholm)
**Stack name:** `secure-personal-cloud-drive`

## Architecture Diagram

<img width="1935" height="1290" alt="architecture" src="https://github.com/user-attachments/assets/31dfabd8-accb-4654-8dc0-e7502c525a73" />


## Service Model
The application runs on six AWS services:

| Layer | Service | Role |
| --- | --- | --- |
| Identity | Amazon Cognito user pool | Sign-up, sign-in, JWT tokens |
| Entry point | Amazon API Gateway (HTTP API) | HTTPS routes, JWT authorizer, public landing page |
| Compute | AWS Lambda (Python 3.12) | API logic, virus scan, pre-sign-up hook |
| File storage | Amazon S3 | Private, encrypted, versioned bucket |
| Metadata | Amazon DynamoDB (on-demand) | File status, quota counter, share tokens, activity log |
| Monitoring | Amazon CloudWatch + Amazon SNS | Dashboard, two alarms, email notification |

Two more services support them without being part of a request:

| Service | Role |
| --- | --- |
| AWS IAM | One least-privilege role shared by the three functions: read and write only under `users/*` in the bucket, and item operations on the one table |
| AWS CloudFormation | Declares and deploys the whole stack from one template |

File bytes never pass through Lambda: the API returns a pre-signed S3 URL and the client
uploads or downloads directly.

## API routes

| Route | Auth | Purpose |
| --- | --- | --- |
| `GET /` | none | Landing page describing the API |
| `POST /upload` | JWT | Reserve a file name, return a pre-signed upload |
| `GET /files` | JWT | List the user's files, used bytes and quota |
| `GET /download/{name}` | JWT | Return a 60-second pre-signed download URL |
| `POST /share` | JWT | Create an expiring public link (1 minute to 7 days) |
| `GET /s/{token}` | none | Open a share link, or HTTP 410 once expired |
| `DELETE /files/{name}` | JWT | Delete a file and free its quota |
| `GET /activity` | JWT | The user's activity log |

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name secure-personal-cloud-drive \
  --capabilities CAPABILITY_IAM \
  --region eu-north-1 \
  --parameter-overrides AlertEmail=you@example.com QuotaMB=50
```

Then open the stack's **Outputs** tab and copy `ApiUrl` and `ClientId` into the test
notebook. Confirm the SNS subscription email to start receiving alarm notifications.

To delete everything: empty the versioned bucket first, then delete the stack.

## Parameters

| Name | Default | Meaning |
| --- | --- | --- |
| `QuotaMB` | 50 | Per-user storage quota in MB |
| `AlertEmail` | - | Address that receives alarm notifications |

## Outputs

`ApiUrl`, `UserPoolId`, `ClientId`, `BucketName`

## Tests

Ten end-to-end tests run against the live API from a Colab notebook: missing token (401),
sign-up and login, upload and download of a clean file, EICAR upload (detected and deleted)
and download of the infected file (409), quota refusal (413), share link before and after
expiry (200 then 410), and the activity log.

A load test fires 100 concurrent `GET /files`: 100 succeeded, 0 failed, 4.66 s wall time,
21.5 req/s, p50 1658 ms, p95 3096 ms.

## Cost

At the documented demo workload (10 users, 2 GB stored, 10,000 requests, 1 GB scanned,
one dashboard, two alarms) the stack costs about **$3.73 per month** at eu-north-1 on-demand
list prices, and nothing while idle.

## Team

| Name | Student ID |
| --- | --- |
| Felademer Ayman | 192200131 |
| Kyrillos Maher | 192200084 |
| Febronia Ragy | 192200120 |

Supervised by Dr. Cherry Aly, teaching assistant Amira Ali.
