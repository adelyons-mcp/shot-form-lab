# Shot Form Lab: Gemini CLI extension

Ask about your basketball shot form: which fundamentals improved or slipped, trends, sessions.

Ask Gemini CLI about your own [Shot Form Lab](https://mcp.adelyons.com/shotformlab) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/shot-form-lab
```

## Connect

1. In the Shot Form Lab app, open **Locker room → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth shotformlab`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_shots`, `form_trend`, `fundamentals_report`, `list_sessions`, `player_overview`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/shotformlab/mcp`.
Step-by-step setup: https://mcp.adelyons.com/shotformlab#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
