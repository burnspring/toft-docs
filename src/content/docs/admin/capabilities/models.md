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
3. **Name the labels apps call.** Apps never name a model id: they call a
   **label**, and the connection's **Labels** list says which model each label
   calls. The first model you add becomes `default`, the label every app can
   call. Add others — `fast`, `summary` — and point each at a model on the list.
   Lowercase letters, digits and hyphens, starting with a letter.
4. **Attach it to apps.** On an app's **Integrations** tab, attach the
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

## Changing and retiring models

Point a label at a different model and every app calling it uses the new model
from its next call — nothing is redeployed or restarted. To retire a model,
**repoint, then remove**: Toft refuses to remove or switch off a model a label
still points at, and says which labels.

Two more refusals keep apps working:

- `default` cannot be deleted. Point it somewhere else instead.
- On Bedrock, a label an app has called with `InvokeModel` in the last 30 days
  cannot be pointed at a model that only takes Converse (anything not
  Anthropic's). Toft names the apps that would break.

An app that sends a model id, or a name that is not a label, is refused
`label_unknown` with the list of labels it can call.

## What you can see

- **Admin → Integrations** shows spend through the model gateway over any range —
  this month, last month, the last 3 or 12 months, or two dates you choose —
  grouped by app, owner, connection, model or label, and by day, week or month.
  **Export CSV** downloads the same rows. A range that includes today keeps
  updating while the page is open.
- Spend is attributed to the app's **owner at the time of the call**, so
  transferring an app does not move its past spend. An app owned by a person rolls
  up to that person, not a team.
- Deleted apps, connections, groups and people stay in the report, marked
  deleted. A deleted person is shown as *a deleted user*.
- Calls are kept for thirteen months, this month included; after that their
  spend is kept month by month, with no end. Daily and weekly views reach back
  thirteen months; monthly views reach back as far as there is spend.
- An app's **Integrations** tab shows its spend today and this month against its
  budget, the labels it can call, its last twelve months, and its recent calls:
  label, model, tokens, cost, and which job run made each call. The app's owners
  and editors see this too, and `toft models <app>` lists the labels from the
  command line.
- Toft records tokens and cost, **never the prompt or the reply**. The figures are
  an estimate at the connection's rates, not the provider's bill.

Spend shown here is only what went through Toft. An app that keeps its own key
and calls a provider directly is not counted, and Toft cannot stop it from doing
so.

## Turning it off

Detach the connection from an app, or switch the attachment off: the app's next
call is refused. A call already streaming is allowed to finish. Changes to the
model list, the labels, budgets and the policy are in the audit log.
