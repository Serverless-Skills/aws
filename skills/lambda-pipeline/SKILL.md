---
name: lambda-pipeline
description: Use when setting up continuous deployment / a CI/CD pipeline that deploys to AWS Lambda from any CI tool (GitHub Actions, GitLab CI, Jenkins, Buildkite), or when the user mentions "lambda ci", "deploy lambda from github actions", "aws oidc role", "github actions aws credentials", or "rig a pipeline for lambda".
---

# Rig a CI/CD pipeline for AWS Lambda

Set up the **vendor-agnostic rigging** so any CI/CD tool can deploy this project
to Lambda on every push: create a least-privilege deploy identity, prefer keyless
OIDC over long-lived keys, and hand back the exact deploy command plus the values
the CI job needs. You prepare the cloud side; the user owns their CI tool and all
secrets.

If credentials or the CLI aren't configured, run `aws-project-setup` first. This
skill assumes the function already exists (or the `lambda-deploy` skill has chosen
a packaging: zip, container image, or SAM) — it rigs the *repeatable* deploy.

> **Guardrails — do not violate:**
> - **Never** print, store, or commit real access keys or secrets. If access keys are used, the user creates and pastes them straight into their CI tool's secret store — they must never land in a file, in chat, or in the repo.
> - **Never** run an interactive login/SSO on the user's behalf — hand them the command and wait.
> - **Do not** pick the user's CI tool for them, and **do not** commit or push anything without asking.

## 1. Write a least-privilege deploy policy

Scope to just what the chosen packaging needs. For a zip/direct-update function:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Action": ["lambda:UpdateFunctionCode", "lambda:UpdateFunctionConfiguration", "lambda:GetFunction"],
      "Resource": "arn:aws:lambda:*:*:function:FUNCTION_NAME" }
  ]
}
```

SAM/container deploys additionally need `cloudformation:*` on the stack, `s3:PutObject`
on the artifacts bucket, `ecr:*` on the repo, and `iam:PassRole` for the function's
execution role — follow `lambda-deploy` for which apply.

## 2. Give CI credentials — prefer KEYLESS OIDC

### Option A (preferred): OIDC role — no long-lived keys

Create an IAM OIDC provider for the CI tool and a role the job assumes. This is
provider-specific; set it up for whichever tool the user names. Example for
**GitHub Actions**:

```sh
# One-time: register GitHub's OIDC provider (skip if it already exists)
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1

# Trust policy scoped to the user's repo (trust-policy.json):
# { "Version":"2012-10-17","Statement":[{
#     "Effect":"Allow",
#     "Principal":{"Federated":"arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"},
#     "Action":"sts:AssumeRoleWithWebIdentity",
#     "Condition":{"StringEquals":{"token.actions.githubusercontent.com:aud":"sts.amazonaws.com"},
#                  "StringLike":{"token.actions.githubusercontent.com:sub":"repo:OWNER/REPO:*"}}}]}   # TODO: the user's repo
ROLE_ARN=$(aws iam create-role --role-name lambda-ci-deployer \
  --assume-role-policy-document file://trust-policy.json --query 'Role.Arn' --output text)
aws iam put-role-policy --role-name lambda-ci-deployer \
  --policy-name lambda-deploy --policy-document file://deploy-policy.json
```

The CI job then needs only the **role ARN** (not a secret) and the region.

### Option B (fallback): IAM user access keys

Universal but long-lived secrets. Create a user, attach the deploy policy, and
have the user download the keys into their CI secret store as `AWS_ACCESS_KEY_ID`
and `AWS_SECRET_ACCESS_KEY`:

```sh
aws iam create-user --user-name lambda-ci-deployer
aws iam put-user-policy --user-name lambda-ci-deployer \
  --policy-name lambda-deploy --policy-document file://deploy-policy.json
# Direct the user to create the access key and paste it into their CI secrets — do not print it here.
aws iam create-access-key --user-name lambda-ci-deployer
```

## 3. The deploy command a CI job runs

After the job authenticates (OIDC role assumption or the access-key env vars),
run the deploy that matches the packaging `lambda-deploy` picked. Zip example:

```sh
zip -r function.zip .   # or your build's artifact
aws lambda update-function-code \
  --function-name FUNCTION_NAME \
  --zip-file fileb://function.zip \
  --region "$AWS_REGION"
```

SAM: `sam build && sam deploy --no-confirm-changeset`. Container: build → push to
ECR → `aws lambda update-function-code --image-uri …`.

## The deploy contract (summarize this back to the user)

- **Command:** the packaging-appropriate deploy above (`update-function-code` / `sam deploy` / image update).
- **Deploy identity:** `lambda-ci-deployer` role (Option A) or user (Option B), least-privilege.
- **Keyless (Option A):** CI needs `AWS_ROLE_ARN` (not secret) + `AWS_REGION`.
- **Keys (Option B):** CI needs the `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` **secrets** + `AWS_REGION`.
- **Trigger:** run on push to the production branch (e.g. `main`).

## Optional: scaffold a starter CI config

If the user names a CI tool, offer to write a starter config with the deploy
command wired in and **every secret/identity left as a placeholder they fill**.
Never insert a real key.

**GitHub Actions (keyless / OIDC)** — `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Lambda
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write        # required for keyless OIDC
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}   # TODO: lambda-ci-deployer role ARN (not secret)
          aws-region: us-east-1                       # TODO: your AWS_REGION
      - run: zip -r function.zip .
      - run: aws lambda update-function-code --function-name FUNCTION_NAME --zip-file fileb://function.zip
```

**GitLab CI (key fallback)** — `.gitlab-ci.yml`:

```yaml
deploy_lambda:
  image: amazon/aws-cli:latest
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  # TODO: define AWS_ACCESS_KEY_ID (masked), AWS_SECRET_ACCESS_KEY (masked), AWS_REGION under Settings → CI/CD → Variables
  before_script:
    - yum install -y zip
  script:
    - zip -r function.zip .
    - aws lambda update-function-code --function-name FUNCTION_NAME --zip-file fileb://function.zip --region "$AWS_REGION"
```

## Troubleshooting

- **`AccessDenied` / `not authorized to perform lambda:UpdateFunctionCode`** — the deploy policy is too narrow or the `Resource` ARN doesn't match the function; widen the policy or fix the function name.
- **`Not authorized to perform sts:AssumeRoleWithWebIdentity`** — the OIDC trust policy `sub` condition doesn't match the repo/branch, or the job is missing `id-token: write`; re-check the trust policy and the `repo:OWNER/REPO:*` pattern.
- **`Could not load credentials`** — Option B keys aren't set (or are masked-but-empty); confirm the CI secrets exist and the region is set.
- **`ResourceConflictException … update in progress`** — a prior deploy is still settling; add a short retry or wait for the function's `LastUpdateStatus` to be `Successful`.
