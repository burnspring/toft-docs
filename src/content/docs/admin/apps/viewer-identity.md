---
title: Viewer identity
description: Where an administrator lets an app learn who is viewing it, and what changes when they do.
---

Every request Toft forwards tells an app **what the caller may do** to it. An app
learns **who the caller is** — their name, email and groups — only when an
administrator turns on viewer identity for that app. It is off for every app
until then, unless an administrator has made it the default for new apps.

## Turning it on

- **In the app:** the app's **Access** tab, **Viewer identity → Can see who is viewing**.
  Whoever may share the app sees the switch; only an administrator can change it.
- **From the API:** `PATCH /api/v1/apps/{id}` with `{"viewer_identity": true}`,
  as an administrator. Anyone else is refused with a hint to ask an
  administrator.

Each change is recorded on Admin → Activity as `app.viewer_identity.change`.

## Making it the default for new apps

**Admin → Settings → Execution → New apps can see who is viewing.** When on, every
app created afterwards starts with viewer identity on — however it was created:
from a repository, an upload, the Gallery or an import. It is still a setting of
each app:

- **Apps that already exist are not changed**, when you turn the default on or off.
  Turn it on for one on its Access tab.
- **An app created while the default is on keeps it** after you turn the default
  off. Turn it off for one on its Access tab.
- Each app that starts with it on has its own `app.viewer_identity.change` row on
  Admin → Activity, by *System*, so you can still see which apps can see their
  viewers and since when.

The person creating the app cannot choose it either way; the default is yours.

## What it does not cover

- **Static sites, rendered documents and batch apps** can't have it: there is no
  process serving requests to tell. Turning it on is refused (`static_app`,
  `document_app` or `batch_app`).
- **On a public app, `email` is always empty**, whatever the setting.
- A request with nobody on it — anonymous, or an API key — carries no identity
  either way.

What an app's code sees, in each language, is in
[What your app learns about a viewer](../../../user/share/viewer/).
