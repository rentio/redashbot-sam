# Slack Bot for Redash on AWS Lambda

This is Slack bot for [Redash](https://redash.io/) built with [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/).

## Features

* Running on AWS Lambda (so low-cost).
* Made with [Bolt](https://slack.dev/bolt-js/concepts) framework (Non-Socket Mode).
* Take a screenshot of query visualization or dashboard.

<img src="./readme.png" width="450">

## Usage

Simply mention the configured bot in Slack with a Redash query or dashboard URL. The bot will take a screenshot of the corresponding visualization or dashboard and post it in the Slack channel.

- Query: `https://<RedashHost>/queries/<id>` takes the query's first visualization. Add `#<visualization id>` to pick another one.
- Dashboard: `https://<RedashHost>/dashboards/<id>-<slug>`. The bot screenshots the dashboard's public URL, so the dashboard must be shared (Share → Allow public access).

The URL's host must match `RedashHost` exactly.

You can also send a message containing `ping` with a mention to the bot, and it will respond with `pong 🏓` and the Node.js version it runs on.

## Prerequisites

- AWS SAM CLI 1.173.0 or later
- AWS CLI (for deployment)
- Docker w/ Compose
- Node.js 26
- ngrok (for local development)

## Setup and Development

**Clone the Repository**

```
git clone https://github.com/rentio/redashbot-sam
cd redashbot-sam
```

**Set Up Local Environment with Docker**

Start Redash and create test data:
```
make setup
docker compose up
```

In another terminal:
```
open http://localhost:5001/users/me
# Login with admin@example.com/password and get User API Key
make REDASH_API_KEY=your-redash-api-key sample_query_and_dashboard
```

**Configure samconfig.yaml**

Copy and edit the sample configuration file:
```
cp samconfig.yaml.sample samconfig.yaml
```

Set the parameter_overrides in the default block. `docker_network` must match the network Docker Compose created (`<directory name>_default`), so keep the directory name `redashbot-sam` or change it accordingly:
```
default:
  # ...
  local_start_api:
    parameters:
      parameter_overrides:
        - Env=development
        - RedashHost=server:5000
        - RedashApiKey=(Redash API Key)
        - SlackBotToken=(Slack Bot User OAuth Token)
        - SlackSigningSecret=(Slack Signing Secret)
      docker_network: "redashbot-sam_default"
      # ...
```

**Expose Local Server with ngrok**

Used to forward Slack events to your local environment:
```
ngrok http 3000
```

Using a fixed domain is recommended:
```
ngrok http --url=your-domain.ngrok-free.app 3000
```

**Configure Slack App**

- Create a Slack workspace
- Create a Slack app
  - Add the following scopes under OAuth & Permissions:
    - app_mentions:read
    - chat:write
    - files:read
    - files:write
  - Under Event Subscriptions:
    - Turn on Enable Events and set the Request URL to your ngrok URL
    - e.g., `https://your-domain.ngrok-free.app/slack/events`
    - Add the `app_mention` event under Subscribe to bot events
  - Install the app to the workspace, then copy the Bot User OAuth Token and the Signing Secret (under Basic Information) into `samconfig.yaml`
- Invite the bot to the channel you want to use

**Run Locally**

```
npm run dev
```

In the local environment, the bot only recognizes URLs whose host is `RedashHost` (`server:5000`), so mention it with e.g. `http://server:5000/queries/1`, not `http://localhost:5001/...`.

If you want to change the font of the output image (e.g. to render Japanese text), add font files to `./layers/dependencies/nodejs/fonts`.

## Deployment

The three secrets (`RedashApiKey`, `SlackBotToken`, `SlackSigningSecret`) are stored in SSM Parameter Store as `SecureString`s instead of `samconfig.yaml`, since this repository is public. `bin/deploy` fetches them at deploy time and merges them with the other `parameter_overrides` in `samconfig.yaml`.

### One-time secrets setup (per environment)

**Register the three secrets in SSM Parameter Store:**

```
aws ssm put-parameter \
  --name "<path in SSM Parameter Store>" \
  --type SecureString \
  --value "<secret value>" \
  --region ap-northeast-1
```

Do this once for each of the three secrets, for each environment (staging/production). `bin/deploy` reads them from `ap-northeast-1`.

**Set up `ssm-paths.yaml` (local only, gitignored):**

```
cp ssm-paths.yaml.sample ssm-paths.yaml
```

Edit it to map each CloudFormation parameter name to the SSM path you registered above, for each environment:

```yaml
staging:
  RedashApiKey: "<path in SSM Parameter Store>"
  SlackBotToken: "<path in SSM Parameter Store>"
  SlackSigningSecret: "<path in SSM Parameter Store>"
production:
  RedashApiKey: "<path in SSM Parameter Store>"
  SlackBotToken: "<path in SSM Parameter Store>"
  SlackSigningSecret: "<path in SSM Parameter Store>"
```

### Staging

**Edit the `staging` section in samconfig.yaml (secrets are not set here):**

```
staging:
  global:
    parameters:
      stack_name: "redashbot-sam-staging"
      region: "ap-northeast-1"
  deploy:
    parameters:
      capabilities:
        - CAPABILITY_IAM
      confirm_changeset: true
      resolve_s3: true
      parameter_overrides:
        - Env=staging
        - RedashHost=<Redash Host URL>
        - LambdaPublicSubnetId=<Public Subnet ID>
        - LambdaSecurityGroupId=<Security Group ID>
```

**Execute the deployment:**

```
npm run deploy:staging

# If you need to specify an AWS profile
npm run deploy:staging -- --profile <profile>
```

**After deployment:**

- Attach an Elastic IP to the Lambda's network interface
- Set the Request URL in your Slack app's Event Subscriptions to the API Gateway endpoint (`https://<api id>.execute-api.ap-northeast-1.amazonaws.com/<Env>/slack/events`)

### Production

**Edit the `production` section in samconfig.yaml (secrets are not set here):**

```
production:
  global:
    parameters:
      stack_name: "redashbot-sam-production"
      region: "ap-northeast-1"
  deploy:
    parameters:
      capabilities:
        - CAPABILITY_IAM
      confirm_changeset: true
      resolve_s3: true
      parameter_overrides:
        - Env=production
        - RedashHost=<Redash Host URL>
        - LambdaPublicSubnetId=<Public Subnet ID>
        - LambdaSecurityGroupId=<Security Group ID>
```

**Execute the deployment:**

```
npm run deploy:production

# If you need to specify an AWS profile
npm run deploy:production -- --profile <profile>
```

**After deployment:**

- Attach an Elastic IP to the Lambda's network interface
- Set the Request URL in your Slack app's Event Subscriptions to the API Gateway endpoint (`https://<api id>.execute-api.ap-northeast-1.amazonaws.com/<Env>/slack/events`)

**NOTE**:
In staging and production, the Lambda function always runs in a VPC (`template.yaml`), so `LambdaPublicSubnetId` and `LambdaSecurityGroupId` are required. Lambda functions in a VPC get no public IP, which is why the Elastic IP above is needed to reach Slack (and Redash, if it is outside the VPC).

## Contributing

Bug reports and pull requests are welcome. Please report issues [here](https://github.com/rentio/redashbot-sam/issues).

## Resources

- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
- [Bolt for JavaScript Documentation](https://tools.slack.dev/bolt-js/)
- [Redash Documentation](https://redash.io/help/)
