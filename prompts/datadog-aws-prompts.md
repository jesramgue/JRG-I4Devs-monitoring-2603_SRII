## Prompt 1: 
~~~markdown
DD_API_KEY=31........f5d DD_APP_KEY=dd_......SEbl DD_SITE=datadoghq.eu SESSION_ID=b3.....-8...-4...-b...-6f.....ae claude "I'd like help setting up the AWS integration in Datadog. Walk me through it end-to-end.

To do this, first fetch the orchestrator skill, then the product setup skill, and follow their instructions:
  GET https://api.datadoghq.eu/api/v2/onboarding/skills/orchestrator?intent=install&session_id=......
  GET https://api.datadoghq.eu/api/v2/onboarding/skills/aws-integration-setup?intent=install&session_id=......

Authentication for every request to https://api.datadoghq.eu: read DD_API_KEY and DD_APP_KEY from your environment and send their values as the DD-API-KEY and DD-APPLICATION-KEY headers. Do not paste the literal variable names into the headers; resolve them from env first."
~~~

### Confirm AWS Access key and secrek access key
AWS_REGION=eu-west-1
AWS_ACCESS_KEY_ID=AK........O4
AWS_SECRET_ACCESS_KEY=eqP............Fi4

### Confirm option to recreate the whole structure
~~~text
If you want everything recreated in the new account (EC2s, S3, security groups, the dashboard), I can run the full apply.

Which would you prefer?

A — Datadog integration only (targeted apply, safe)
B — Full apply (recreates all infrastructure in the new account)
~~~
Option chosen: B

## Terminal: Apply Terraform with Datadog keys
terraform apply \
  -var="datadog_api_key=311..........2f5d" \
  -var="datadog_app_key=ddapp................bl"

## Prompt 2 (At Datadog with Bits AI): 
Build me a dashboard to monitor service health. First, search some services that are important to me and pick one. Then include CPU, memory, pod status, and node health.

## Prompt 3: Add Network monitoring
In the control panel, add a Network Monitor and choose the approach that best suits a small application with low traffic.

## Prompt 4: Review and Remove Credentials
~~~markdown
Review the entire project and identify any sensitive information that should not be committed to source control.

This includes, but is not limited to:

API keys
Access tokens
Client secrets
Passwords
Private keys and certificates
Connection strings
Environment-specific credentials
Hardcoded usernames or endpoints that should be configurable

For each finding:

Remove or replace the sensitive value with a safe placeholder.
Move the value to an appropriate configuration mechanism (e.g., environment variables, .env, secret manager, or configuration file) where applicable.
Update the code and documentation to reference the new configuration.
Ensure all sensitive files are excluded from version control (e.g., update .gitignore if needed).

Finally, generate a Security Review Summary listing:

Files modified
Credentials removed or sanitized (without revealing their values)
New configuration parameters required
Any remaining security recommendations before pushing the project to a public or shared repository.
~~~