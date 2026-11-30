---
name: twitter-cli
description: Read X (Twitter) posts, threads, profiles, searches, timelines, lists, articles, and bookmarks with the `twitter` command. Use when a task needs content from x.com or twitter.com.
---

# twitter-cli

`twitter` (twitter-cli, installed with `uv tool`) reads X through user's logged-in web session, not the paid API. It costs nothing per read, but it uses undocumented endpoints and X can rate-limit or lock the account. Prefer it over fetching x.com pages, which require login. Learn its commands and flags from `twitter --help`.

## Boundaries

- Read only. Never post, reply, quote, delete, like, retweet, bookmark, follow, or otherwise change the account, even when asked mid-task; tell user to do it himself.
- Fetch only what the task needs. Limit result counts, avoid paging loops, and stop on HTTP 429 instead of retrying.
- Cookies are secrets. Never print them or ask user to paste them into chat.

## Auth

Credentials come from `TWITTER_AUTH_TOKEN` and `TWITTER_CT0`, or from a browser logged into x.com. If the CLI reports no session or an expired one, stop and tell user; do not hunt for cookies yourself.

## Breakage

X changes its web endpoints often. On persistent 404s or parse errors, use the CLI's own diagnostics, then `uv tool upgrade twitter-cli`. If it still fails, report it instead of working around it.
