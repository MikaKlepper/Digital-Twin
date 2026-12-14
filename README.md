# Mika’s Digital Twin

Explore Mika’s career, skills, and projects through a conversational portfolio. The twin answers in the first person using a profile, career summary, LinkedIn export, and notes on how Mika writes.

The **Next.js** chat sends each message to **FastAPI**, which combines the profile and conversation history into a request to **Amazon Bedrock**. The browser keeps the session ID until you refresh the page. A refresh starts a new conversation and leaves the previous history on the server.

## Run locally

You'll need Python 3.12, uv, Node.js 20.9+ with npm, and AWS credentials available to boto3. Your AWS identity needs permission to invoke the selected Bedrock model in the configured region.

**Local chat calls AWS and can incur charges.** The default model is `global.amazon.nova-2-lite-v1:0` in `us-east-1`. No OpenAI key is required.

### 1. Start the API

From the repository root, run the following in one terminal. The backend reads profile files relative to the working directory, so start it inside `backend/`.

```sh
cd backend
uv sync --locked
uv run uvicorn server:app --reload --port 8000
```

Open [the health endpoint](http://localhost:8000/health) to check the configured model or [the API docs](http://localhost:8000/docs) to try requests. The health check does not invoke Bedrock.

### 2. Start the web app

In a second terminal, start from the repository root.

```sh
cd frontend
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000) and ask **“Which project best shows how you approach a technical problem?”** Then ask a follow-up to check that the twin remembers the conversation.

### 3. Test chat directly

To verify Bedrock access independently of the UI, send a message to the API.

```sh
curl -sS http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"What skills do you use most often?"}'
```

The response contains `response` and `session_id`. Include that ID as `session_id` in the next POST to continue the conversation. Use `GET /conversation/{session_id}` to read its saved messages.

## Make the twin your own

Edit the files in [backend/data](backend/data), then restart the API.

| File | What to put there |
| --- | --- |
| `facts.json` | Structured profile details. Keep the required `name` and `full_name` keys. |
| `summary.txt` | Career highlights, projects, and examples you want the twin to draw on. |
| `style.txt` | Tone, vocabulary, and examples of how you speak. |
| `linkedin.pdf` | Optional LinkedIn export with extractable text. |

[context.py](backend/context.py) builds the model instructions. Update the visible name in [page.tsx](frontend/app/page.tsx) separately. The [chat component](frontend/components/twin.tsx) controls the greeting, avatar, and session handling.

**Review personal data before publishing.** The profile files are tracked in Git, packaged with Lambda, and used in Bedrock requests. The API saves chat history and serves it by session ID without a sign-in check. Avoid sensitive information and add access controls before using it for private conversations.

## Configuration

Set backend overrides in `backend/.env` and frontend overrides in `frontend/.env.local`. The defaults work together on ports 8000 and 3000.

| Variable | Local default | Purpose |
| --- | --- | --- |
| `DEFAULT_AWS_REGION` | `us-east-1` | Region for the Bedrock client |
| `BEDROCK_MODEL_ID` | `global.amazon.nova-2-lite-v1:0` | Model or inference profile available to your AWS identity |
| `CORS_ORIGINS` | `http://localhost:3000` | Comma-separated browser origins without spaces |
| `MEMORY_DIR` | `../memory` | Local JSON storage relative to `backend/` |
| `USE_S3` | `false` | Set to `true` to store conversations in S3 |
| `S3_BUCKET` | Unset | Bucket name when S3 storage is enabled |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | API base URL used by the frontend, without a trailing slash |

If chat returns **403**, check the AWS identity, region, and model permissions. If curl works but the browser fails, compare the browser origin with `CORS_ORIGINS` and check `NEXT_PUBLIC_API_URL`. Restart the affected service after changing its environment.

## Deploy to AWS

CloudFront serves the static frontend from S3. API Gateway forwards requests to Lambda, which calls Bedrock and saves conversations in a separate S3 bucket.

Install Terraform and the AWS CLI, start Docker for Lambda packaging, and confirm the target AWS account. Both scripts below **automatically apply Terraform changes** and can create billable resources. Deployment also deletes files from the frontend bucket that are absent from the new build.

Run from the repository root. The example uses the scripts’ default region, `eu-north-1`. Set both variables explicitly so the AWS provider and Terraform state use the same region.

```sh
export AWS_REGION=eu-north-1
export DEFAULT_AWS_REGION="$AWS_REGION"
aws sts get-caller-identity

# Once per project and account, create the state bucket and lock table.
./scripts/bootstrap-terraform.sh twin "$AWS_REGION"

# Package Lambda, apply infrastructure, build the site, and upload it.
./scripts/deploy.sh dev twin
```

Open the CloudFront URL printed by the script. For `dev` and `test`, review [terraform.tfvars](terraform/terraform.tfvars). For `prod`, [prod.tfvars](terraform/prod.tfvars) enables a custom domain with an empty `root_domain`. Set the domain or disable that option before deploying.

### GitHub Actions

[Deploy Digital Twin](.github/workflows/deploy.yaml) deploys pushes to `main` to `dev`. Manual runs support `dev`, `test`, and `prod`. Bootstrap the state backend first, configure an AWS role that trusts GitHub Actions through OIDC, and provide the workflow secrets `AWS_ROLE_ARN`, `AWS_ACCOUNT_ID`, and `DEFAULT_AWS_REGION`. The workflow invalidates CloudFront after deployment.
