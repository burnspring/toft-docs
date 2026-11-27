---
title: Calling a model
description: Call Amazon Bedrock or OpenRouter models from your app with the provider's own client, through Toft, with no key of your own.
---

When an administrator has attached **Amazon Bedrock** or **OpenRouter** to your
app, call models with the provider's own client. There is no Toft SDK call to
make and no key to configure: Toft sets the client's environment when your app
starts, using your app's own token as the key, and every call goes through Toft.

| Attached | Toft sets | Then |
|---|---|---|
| Bedrock | `AWS_BEARER_TOKEN_BEDROCK`, `AWS_ENDPOINT_URL_BEDROCK_RUNTIME`, `ANTHROPIC_BEDROCK_BASE_URL`, and `AWS_REGION` if you set none | The AWS SDK and Anthropic's Bedrock SDK work unchanged |
| OpenRouter | `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | Pass both to an OpenAI-compatible client |

## Bedrock

```python
import boto3

bedrock = boto3.client("bedrock-runtime")
reply = bedrock.converse(
    modelId="us.anthropic.claude-haiku-4-5-20251001-v1:0",
    messages=[{"role": "user", "content": [{"text": "Summarise this week's tickets"}]}],
)
```

`converse` works for every model the connection offers. `invoke_model` works for
Anthropic models only.

## OpenRouter

```python
import os
from openai import OpenAI

client = OpenAI(base_url=os.environ["OPENROUTER_BASE_URL"],
                api_key=os.environ["OPENROUTER_API_KEY"])
reply = client.chat.completions.create(
    model="anthropic/claude-haiku-4.5",
    messages=[{"role": "user", "content": "Summarise this week's tickets"}],
)
```

Toft never sets `OPENAI_BASE_URL`, so a client that also talks to OpenAI directly
is not redirected. `client.models.list()` returns the models your app may call.

## When Toft says no

Refusals arrive as your client's normal error, with Toft's code at the start of
the message.

| Code | Meaning |
|---|---|
| `bedrock_not_attached`, `openrouter_not_attached` | No connection is attached to this app |
| `bedrock_disabled`, `openrouter_disabled` | It is attached and switched off |
| `model_not_offered` | That model is not on the connection's list |
| `invoke_not_offered` | `invoke_model` on a non-Anthropic model — use `converse` |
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
- Toft records each call's tokens and cost — never the prompt or the reply. Your
  app's spend is on its Integrations tab.
