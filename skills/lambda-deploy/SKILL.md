---
name: lambda-deploy
description: Use when deploying serverless functions to AWS Lambda, or when the user mentions "Lambda", "deploy function to AWS", "AWS SAM", "Serverless Framework", "serverless.yml", or "template.yaml". Covers zip packaging, CLI deployment, SAM, and Serverless Framework setups.
---

# Deploy to AWS Lambda

AWS Lambda runs code in response to events (HTTP requests via API Gateway, S3 triggers, DynamoDB streams, etc.) without provisioning servers. It is the flagship AWS serverless product.

If your credentials or CLI environment are not configured yet, run the `aws-project-setup` skill first.

## Choose Your Deployment Flow

1. **Direct Zip Deploy (CLI):** Best for single, simple standalone functions with no complex infrastructure dependencies.
2. **AWS SAM (Serverless Application Model):** AWS's official cloudformation-backed CLI framework. Best for native, production AWS-first applications.
3. **Serverless Framework (`serverless.yml`):** Multi-cloud node-based framework. Highly popular, extremely fast setup.

---

## Method 1: Direct Zip Deploy (AWS CLI)

### 1. Prepare an IAM Execution Role
Lambda requires an execution role with permissions to run and write logs. 
Create `trust-policy.json`:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
Create the role:
```sh
ROLE_ARN=$(aws iam create-role --role-name lambda-execution-role --assume-role-policy-document file://trust-policy.json --query 'Role.Arn' --output text)
aws iam attach-role-policy --role-name lambda-execution-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

### 2. Package and Deploy
Zip your index file (e.g. `index.js` or `lambda_function.py`):
```sh
zip function.zip index.js
```
Deploy the function:
```sh
aws lambda create-function \
  --function-name my-serverless-function \
  --runtime nodejs18.x \
  --zip-file fileb://function.zip \
  --handler index.handler \
  --role "$ROLE_ARN"
```
To update an existing function:
```sh
aws lambda update-function-code \
  --function-name my-serverless-function \
  --zip-file fileb://function.zip
```

---

## Method 2: Serverless Framework (`serverless.yml`)

### 1. Create Configuration
Create `serverless.yml` in your project root:
```yaml
service: my-serverless-app
provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1

functions:
  hello:
    handler: handler.hello
    events:
      - httpApi: 'GET /hello'
```

### 2. Deploy
```sh
npx serverless deploy
```

---

## Verify Deployment

To verify your function's execution directly from the command line:

```sh
aws lambda invoke --function-name my-serverless-function response.json
cat response.json
```
For API Gateway endpoints deployed via SAM/Serverless:
```sh
URL="https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/hello"
curl -fsS "$URL" && echo "  <- OK"
```

---

## Troubleshooting

- **`Execution role ... is not ready`** — When creating a role and a Lambda function in rapid succession, the role may take several seconds to propagate across AWS. Wait 5-10 seconds and retry.
- **`Handler ... missing or invalid`** — The entrypoint is misnamed. Ensure the runtime environment matches your file structure (e.g., if index file is `index.js` exporting `exports.handler`, the CLI argument must be `--handler index.handler`).
- **`Task timed out after 3.00 seconds`** — Your function ran longer than the default 3-second timeout, or is hanging on a database connection. Increase timeout using:
  ```sh
  aws lambda update-function-configuration --function-name my-serverless-function --timeout 15
  ```
