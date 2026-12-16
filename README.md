# Serverless Hello World on AWS

A starter HTTP API on AWS Lambda, defined with the Serverless Framework and runnable locally.

## What it includes

- A Node.js Lambda handler that returns a JSON response with the incoming event
- An HTTP `GET /` route defined in `serverless.yml`
- Local emulation with `serverless-offline`

## Tech stack

Node.js 18, AWS Lambda, API Gateway, Serverless Framework 3

## Getting started

```bash
npm install
npx serverless@3 offline
```

To deploy, configure AWS credentials and run `npx serverless@3 deploy`.
