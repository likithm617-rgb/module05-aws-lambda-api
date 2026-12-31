# Module 05: AWS Lambda & Serverless

Built a serverless HTTP endpoint using AWS Lambda (Python) and Amazon API Gateway HTTP API, with execution logs monitored in Amazon CloudWatch.

- **Lambda Function:** `likith-hello-api` (Python)
- **API Gateway:** `likith-hello-http-api` (`ble35w83w7`, HTTP API)
- **Route:** `GET /hello` (optional `?name=` query parameter)
- **Region:** `ap-south-1`
- **CloudWatch Log Group:** `/aws/lambda/likith-hello-api` (`arn:aws:logs:ap-south-1:760396521326:log-group:/aws/lambda/likith-hello-api:*`)
- **Invoke URL:** `https://ble35w83w7.execute-api.ap-south-1.amazonaws.com/hello`

## Verification

![CloudWatch Log Group](screenshots/cloudwatch-logs.png)
