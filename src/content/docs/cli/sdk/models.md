---
title: Calling a model
description: Call Amazon Bedrock or OpenRouter models from your app with the provider's own client, through Toft, with no key of your own.
---

When an administrator has attached **Amazon Bedrock** or **OpenRouter** to your
app, call models with the provider's own client. There is no key to configure:
Toft sets the client's environment when your app starts, using your app's own
token as the key, and every call goes through Toft.

**Name a label, never a model id.** An administrator gives each connection's
models labels — `default` always exists, and others such as `fast` may — and your
app passes the label where the client expects a model id. When the administrator
points a label at a newer model, your app uses it from its next call, with no
change and no redeploy. A model id is refused.

| Attached | Toft sets | Then |
|---|---|---|
| Bedrock | `AWS_BEARER_TOKEN_BEDROCK`, `AWS_ENDPOINT_URL_BEDROCK_RUNTIME`, `ANTHROPIC_BEDROCK_BASE_URL`, and `AWS_REGION` / `AWS_DEFAULT_REGION` if you set neither | The AWS SDK and Anthropic's Bedrock SDK work unchanged |
| OpenRouter | `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | Pass both to an OpenAI-compatible client |

## Bedrock

```python
import boto3

bedrock = boto3.client("bedrock-runtime")
reply = bedrock.converse(
    modelId="default",
    messages=[{"role": "user", "content": [{"text": "Summarise this week's tickets"}]}],
)
```

`converse` works through every label. `invoke_model` works through a label that
calls one of Anthropic's models.

## OpenRouter

```python
import os
from openai import OpenAI

client = OpenAI(base_url=os.environ["OPENROUTER_BASE_URL"],
                api_key=os.environ["OPENROUTER_API_KEY"])
reply = client.chat.completions.create(
    model="default",
    messages=[{"role": "user", "content": "Summarise this week's tickets"}],
)
```

Toft never sets `OPENAI_BASE_URL`, so a client that also talks to OpenAI directly
is not redirected. `client.models.list()` returns the labels your app may call.

## Which labels you can call

```python
import toft
for m in toft.models():          # Node: await toft.models()  Go: toft.Models(ctx)  R: models()
    print(m.kind, m.name, m.model, m.input_per_mtok, m.default)
```

The list is read each time you ask, so it is never out of date. `toft models` on
the command line prints the same.

## When Toft says no

Refusals arrive as your client's normal error, with Toft's code at the start of
the message.

| Code | Meaning |
|---|---|
| `bedrock_not_attached`, `openrouter_not_attached` | No connection is attached to this app |
| `bedrock_disabled`, `openrouter_disabled` | It is attached and switched off |
| `label_unknown` | The name is not one of the connection's labels — a model id included. The message lists the labels you can call |
| `invoke_not_offered` | `invoke_model` through a label that calls a non-Anthropic model — use `converse` |
| `model_budget_exceeded` | The app's daily or monthly budget is spent; retrying will not help until it resets |
| `model_calls_in_flight` | The app already has eight calls open — wait for one |

Check ahead with `toft.app.can("bedrock")` or `toft.app.can("openrouter")`, and
say on your page that the app has no model access when it is false.

## Good to know

- **Jobs work the same way**, and their calls are counted against the run.
- **Attaching takes effect when the app next starts.** While attached, your own
  values for these variables are set aside; they come back after a detach.
- **The bearer token applies to every Bedrock service** in the AWS SDK, so calls
  your app makes to Bedrock agents or knowledge bases with its own role will fail
  while Bedrock is attached.
- Toft records each call's label, model, tokens and cost — never the prompt or
  the reply. Your app's spend, by month, is on its Integrations tab.
