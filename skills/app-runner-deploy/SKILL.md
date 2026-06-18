---
name: app-runner-deploy
description: Use when deploying a serverless container, API, or web service on AWS App Runner, or when the user mentions "AWS App Runner", "deploy container to AWS", "App Runner service", or wants a fully managed container service deployed on AWS.
---

# Deploy to AWS App Runner

AWS App Runner is a fully managed service that makes it easy for developers to quickly deploy containerized web applications and APIs, at scale and with no prior infrastructure experience. It is the AWS equivalent of Google Cloud Run, automatically handling load balancing, TLS certificates, Auto Scaling, and container orchestration.

If your credentials or CLI environment are not configured yet, run the `aws-project-setup` skill first.

## Choose Your Deployment Source

App Runner supports two deployment styles:
1. **Container Image (Registry-based):** Deploy pre-built images from Amazon Elastic Container Registry (ECR).
2. **Source Code (GitHub-based):** Connect your GitHub repository, and App Runner automatically builds and deploys your code using managed buildpacks (Node.js, Python, Python, Go, Java).

---

## Method 1: Deploying a Container Image (AWS CLI)

To deploy using a container image, your image must be stored in Amazon ECR.

### 1. Build and Push your Image to ECR
```sh
# Create a repository
aws ecr create-repository --repository-name my-app-runner-service --region us-east-1

# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag and push your local image
docker tag my-local-app:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app-runner-service:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app-runner-service:latest
```

### 2. Create the App Runner Service
App Runner requires an IAM Access Role (`AppRunnerECRAccessRole`) to pull images from ECR.

Create an input file `app-runner-service.json`:
```json
{
  "ServiceName": "my-app-runner-service",
  "SourceConfiguration": {
    "ImageRepository": {
      "ImageIdentifier": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app-runner-service:latest",
      "ImageRepositoryType": "ECR",
      "ImageConfiguration": {
        "Port": "8080",
        "RuntimeEnvironmentVariables": [
          { "Name": "NODE_ENV", "Value": "production" }
        ]
      }
    },
    "AutoDeploymentsEnabled": true
  }
}
```

Deploy the service:
```sh
aws apprunner create-service --cli-input-json file://app-runner-service.json --region us-east-1
```

---

## Verify Deployment

To verify your App Runner service status and retrieve its active, secure public URL:

```sh
aws apprunner list-services --region us-east-1 --query 'ServiceSummaryList[?ServiceName==`my-app-runner-service`].[ServiceUrl, Status]' --output table
```

Once the `Status` is `RUNNING`, call the endpoint with curl:
```sh
URL=$(aws apprunner list-services --region us-east-1 --query 'ServiceSummaryList[?ServiceName==`my-app-runner-service`].ServiceUrl' --output text)
curl -fsS "https://$URL" && echo "  <- OK"
```

---

## Troubleshooting

- **`App Runner cannot pull the image`** — Ensure you have associated the correct ECR Access Role with your App Runner service and that the image URI is typed correctly.
- **`Port issue / Health check failed`** — App Runner directs HTTP requests to a specific container port (usually `8080` or `80`). If your container listens on a different port, you must configure the `"Port"` option under `"ImageConfiguration"` to match.
- **`Deploy is taking extremely long`** — Deployments can take 3-5 minutes as App Runner provisions load balancers and rolls out health checks. You can tail live deploy logs directly via the AWS Console or using:
  ```sh
  SERVICE_ARN=$(aws apprunner list-services --region us-east-1 --query 'ServiceSummaryList[?ServiceName==`my-app-runner-service`].ServiceArn' --output text)
  aws apprunner list-operations --service-arn "$SERVICE_ARN" --region us-east-1
  ```
