# agentify-template-support-inbox

**Support inbox first responder.** Sits on the help page every customer opens, so it meets most support questions first.

| | |
| --- | --- |
| Framework | Strands (descriptor `strands`) |
| Channels | Website chat |
| Runs on | Amazon Bedrock AgentCore, in your own AWS account |
| Suggested model | Claude Haiku 4.5 on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) |

Create it from https://agentify.fyi/templates/support-inbox

## What you will be asked

When you create the project, Agentify asks for:

- Business name
- Product summary
- Refund policy
- Support hours
- Support email

Agentify writes your answers into the agent's system prompt. The prompt is not
in this repository: `prompts/system.md` is a generic placeholder.

## Suggested model

Claude Haiku 4.5 on Amazon Bedrock on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), through Agentify's reserved
`bedrock-default` binding. Pick another model in Agentify; the code does not change.

## Deploy with Agentify

1. Open https://agentify.fyi/templates/support-inbox and sign in.
2. Click **Use this template** and answer the questions above. Agentify makes your
   own copy of this repository and creates the project with the prompt filled in.
3. Deploy. Later pushes to `main` deploy again.

## No keys or secrets

This repository holds no keys, tokens, account ids or secrets, and no `.env`
file. Add credentials in Agentify; they stay in its secret store and reach the
agent as environment variables. The `no-secrets` workflow runs gitleaks on
every push and pull request and fails if anything looks like a key.

## How the agent works

A Strands agent scaffolded by Agentify. The model drives the loop: it decides
when to call a tool, and the loop runs until the agent answers.

### Layout

- `agent/main.py`: the entry point the container runs.
- `Dockerfile`: the container definition AgentCore runs (Python 3.12, Strands 1.10.0).
- `agentify.yaml`: the Agent_Manifest: prompts, Model_Binding, secret references.

### Prompts

Edited in Agentify and written to `agentify.yaml`:

- `system`: standing instructions the loop runs under, required.
- `tool.selection`: when to reach for a tool instead of answering.
- `safety`: the refusals and limits that hold regardless of the request.

### Models

This image installs the Bedrock and OpenAI model providers. Which one runs is
the Model_Binding in `agentify.yaml`, so switching providers is a
configuration change rather than a code change.

### Session memory

Turned on per deployment. When it is on, each turn is recorded in the AgentCore
memory store the generated template provisions, and turns are retained for
the configured session lifetime. When it is off the agent answers statelessly
and the execution role carries no memory permission at all.

### Secrets

This repository holds no credential values. Each secret is a Secret_Store
reference by name in `agentify.yaml`; the runtime resolves it and exposes the
value as an environment variable. `MCP_SERVER_TOKEN` is the one this scaffold
reads, and only when a secret is bound to it.

### Building and deploying

Agentify builds the container image for this agent from its own container
definition, so this repository has no Dockerfile. A Dockerfile added here is
replaced at build time. Push to the tracked branch to deploy.
