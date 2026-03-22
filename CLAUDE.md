# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Udemy course repository for the **Serverless Framework Bootcamp** by Codingly.io. It contains AWS Lambda microservices built with the Serverless Framework and Node.js.

## Project Structure

- `subastas-service/` — Main service (auctions service). Each top-level directory is expected to be an independent Serverless Framework service.

## Common Commands

All commands should be run from within the service directory (e.g., `subastas-service/`):

```bash
# Install dependencies
npm install

# Deploy to AWS (defaults to dev stage)
sls deploy

# Deploy to a specific stage
sls deploy --stage prod

# Invoke a function locally
sls invoke local --function hello

# Invoke a deployed function
sls invoke --function hello --stage dev

# View function logs
sls logs --function hello --stage dev --tail

# Remove deployed stack
sls remove --stage dev
```

## Architecture

- **Runtime**: Node.js 20.x on AWS Lambda
- **Framework**: Serverless Framework v3+
- **Plugins**:
  - `serverless-pseudo-parameters` — Allows `#{AWS::Region}` and `#{AWS::AccountId}` syntax in `serverless.yml`
  - `serverless-bundle` — Zero-config webpack bundler with Babel (ES6/ES7 support, no separate webpack config needed)
- **Handler pattern**: ES module syntax (`.mjs` files), export named `handler`

### Handler convention

```javascript
// src/handlers/<name>.mjs
async function myHandler(event, context) {
  return {
    statusCode: 200,
    body: JSON.stringify({ ... }),
  };
}

export const handler = myHandler;
```

### serverless.yml structure

- Stage defaults to `dev` via `${opt:stage, 'dev'}`
- Memory set to 256MB by default
- HTTP events use API Gateway (REST API)

## AWS Configuration

Deployment requires AWS credentials configured locally (`~/.aws/credentials`) or via environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).
