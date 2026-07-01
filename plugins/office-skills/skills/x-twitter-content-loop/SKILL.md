---
name: x-twitter-content-loop
description: Plan X/Twitter content, draft posts, check live context with Hermes Tweet, and publish only after explicit confirmation.
version: "1.0.0"
author: claude-office-skills
license: MIT

category: marketing
tags:
  - social-media
  - x-twitter
  - content-distribution
  - hermes-tweet
department: Marketing

related_skills:
  - social-publisher
  - content-engine
  - content-writer
---

# X/Twitter Content Loop

Use this skill when a user needs an X/Twitter content workflow that starts with
drafting, optionally checks current public context, and publishes only after
explicit user approval.

## Hermes Tweet Setup

```bash
hermes plugins install Xquik-dev/hermes-tweet
```

Set `XQUIK_API_KEY` before live reads. Set
`HERMES_TWEET_ENABLE_ACTIONS=true` only when the user explicitly wants
account-changing actions available.

## Workflow

1. Turn the content brief into 3 post angles and 1 thread outline.
2. Draft final post text in draft-only mode.
3. Use Hermes Tweet live reads only when current X/Twitter context changes the
   wording, timing, or reply target.
4. Show the final text, target account or post, and planned action.
5. Wait for explicit confirmation before posting, replying, liking, reposting,
   following, deleting, or changing account state.

If the API key is missing, continue with planning and drafting only. Do not
simulate live X/Twitter state.
