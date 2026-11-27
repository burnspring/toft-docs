---
title: Model access
description: Let apps call models on Amazon Bedrock or OpenRouter through Toft, which holds the credential, meters every call and enforces each app's budget.
---

Apps can call models on **Amazon Bedrock** and **OpenRouter** without holding a
provider key. Toft holds the credential, every call goes through Toft, and each
call is recorded with its tokens and cost against the app that made it. Set it up
in **Admin → Integrations**, like any other integration.

| | Amazon Bedrock | OpenRouter |
|---|---|---|
| Credential | None stored — Toft uses its own AWS role (the instance role, IRSA on EKS, or the ECS task role) | The account's API key, stored encrypted |
| Scope | One AWS region per connection | One OpenRouter account per connection |
| Clients apps use | The AWS SDK, or Anthropic's Bedrock SDK | Any OpenAI-compatible client |
| Cost of a call | Tokens at the rates on the connection's model list | What OpenRouter reports it charged |

## Set it up

1. **Create the connection.** In **Admin → Integrations**, add an Amazon Bedrock
   connection and give it a region such as `us-east-1`, or an OpenRouter
   connection with its API key. Toft checks it on the spot: for Bedrock it reads
   the AWS account its own credentials belong to and shows it; for OpenRouter it
   asks OpenRouter about the key. An install with no AWS credentials cannot create
   a Bedrock connection.
2. **Choose the models.** Open the connection's **Models** list and add each model
   apps may call, by the id the provider uses — for example
   `us.anthropic.claude-haiku-4-5-20251001-v1:0` or `anthropic/claude-haiku-4.5`.
   Prices are filled in from the published list; correct them if your account is
   billed differently. **A model not on the list is refused**, whatever the
   provider would answer.
3. **Attach it to apps.** On an app's **Integrations** tab, attach the
   connection. The app picks it up on its next start.

Your role needs Bedrock model access in the region (`bedrock:InvokeModel` and
`bedrock:InvokeModelWithResponseStream`), and the models must be enabled in the
Bedrock console.

## Budgets

| Setting | Where | Effect |
|---|---|---|
| Default budget | Admin → Integrations, model spend | A daily and a monthly limit in US dollars for every app without its own. Empty means no limit |
| An app's budget | The app's Integrations tab | Replaces the default for that app |
| When a budget is spent | Admin → Integrations | **Block** (the default) refuses the app's next call until the day or month turns; **Warn** lets it through and logs it |

Days and months are UTC. A budget is checked before each call, and a call's cost
is known only when it ends, so an app can go past its budget by the calls it
already has open — at most eight at once.

## What you can see

- **Admin → Integrations** shows spend through the model gateway per app over the
  last month.
- An app's **Integrations** tab shows its spend today and this month, its budget,
  and its recent calls: model, tokens, cost, and which job run made each call.
- Toft records tokens and cost, **never the prompt or the reply**.

Spend shown here is only what went through Toft. An app that keeps its own key
and calls a provider directly is not counted, and Toft cannot stop it from doing
so.

## Turning it off

Detach the connection from an app, or switch the attachment off: the app's next
call is refused. A call already streaming is allowed to finish. Changes to the
model list, budgets and the policy are in the audit log.
