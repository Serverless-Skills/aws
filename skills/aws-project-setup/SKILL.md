---
name: aws-project-setup
description: Use when configuring AWS credentials, AWS CLI profiles, setting an active region, verifying IAM permissions, or when the user mentions "aws configure", "aws profile", "aws credentials", or wants to verify they can access AWS.
---

# AWS Project Setup

Setting up your local environment and verifying authentication is the foundation for all AWS serverless deployments. 

## Credentials and Profile Setup

AWS CLI uses named profiles stored in `~/.aws/credentials` and `~/.aws/config`.

1. **Configure credentials:**
   ```sh
   aws configure --profile s8sskills
   ```
   Provide your `AWS Access Key ID`, `AWS Secret Access Key`, default region (e.g. `us-east-1`), and default output format (`json`).

2. **Set active profile environment variable (optional but recommended):**
   ```sh
   export AWS_PROFILE=s8sskills
   ```
   This ensures all subsequent CLI commands target your dedicated project profile automatically without appending `--profile`.

## Verify Authentication

Confirm your active identity and verify that you are authenticated to the correct AWS account:

```sh
aws sts get-caller-identity
```
Example Output:
```json
{
    "UserId": "AIDASAMPLESAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/s8sskills-deployer"
}
```

## Verify IAM Permissions

Verify that your credentials have basic read access to verify S3, Lambda, and App Runner configurations:

```sh
aws s3 ls && echo "S3 Connection OK"
```

## Troubleshooting

- **`ExpiredToken` or `InvalidClientTokenId`** — Your session token has expired or your credentials are typed incorrectly. Re-run `aws configure` or refresh your temporary SSO/MFA credentials.
- **`The config profile (s8sskills) could not be found`** — Check if you have defined the profile correctly. List your profiles with:
  ```sh
  aws configure list-profiles
  ```
- **`AccessDenied` on STS/S3** — Your active IAM User/Role does not have permission to execute that command. Ensure your administrator has granted you sufficient permissions (such as `PowerUserAccess` or a tailored serverless deployment policy).
