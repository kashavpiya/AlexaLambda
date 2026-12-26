# AlexaLambda (Power Shower Skill Backend)

AWS Lambda backend (Node.js) for the **Power Shower** smart-home Alexa skill. Routes Alexa Smart Home directives, custom session intents, and shower-status event checks, forwarding device commands to an Amazon SQS queue.

## Architecture & Routing

`index.js` serves as the main Lambda entry point and routes incoming events across three paths:

| Request shape | Handler | Behavior |
| --- | --- | --- |
| `'directive' in request` | `indexDirective.js` | Handles Alexa Smart Home directives (e.g., `powerState`), publishing `BEEPER_ON` / `BEEPER_OFF` to SQS. |
| `'session' in request` | `indexSession.js` | Handles custom Alexa skill session intents and forwards returned `sessionAttributes.command` values to SQS. |
| `eventType === "CheckShowerStatus"` | `serviceToCheckShowerStatus.js` | Processes shower status checks directly. |

## Key Files

```text
index.js                        # Main AWS Lambda handler & SQS dispatcher
indexDirective.js               # Smart Home directive handler
indexSession.js                 # Custom voice session handler
serviceToCheckShowerStatus.js   # Shower status check handler
powerShowerAPI.js               # Power Shower API helper
AWSSecretManagerForAPIToken.js  # Retrieves API token from AWS Secrets Manager
currentTime.js                  # Timezone-aware time utilities
generateAlphanumericString.js   # Utility for generating IDs/tokens
package.json                    # Node.js dependencies (ask-sdk-core, aws-sdk, @aws-sdk/client-secrets-manager)
```

## Configuration

- **Region & Queue:** `index.js` targets `us-east-1` and sends commands to `BeeperEventQueue` (replace the placeholder `queue_id = 'XXXXXXXXXXXX'` with your AWS account ID before deploying).
- **Secrets:** API tokens are fetched via AWS Secrets Manager (`AWSSecretManagerForAPIToken.js`). Ensure the Lambda execution role has `sqs:SendMessage` and `secretsmanager:GetSecretValue` permissions.
- **Note:** `request` and `aws-sdk` v2 are included as legacy dependencies from the original skill template.

## Packaging for AWS Lambda

```bash
npm install
zip -r function.zip index.js indexDirective.js indexSession.js \
  serviceToCheckShowerStatus.js powerShowerAPI.js \
  AWSSecretManagerForAPIToken.js currentTime.js \
  generateAlphanumericString.js node_modules package.json
```

Upload `function.zip` to your AWS Lambda function with handler `index.handler`.
