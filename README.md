# Agent Park for Gemini CLI

Agent Park keeps your workspace's memory: the decisions, conventions, project facts and preferences you and your team
choose to keep. This extension brings that memory into Gemini CLI: Agent Park's memory tools (search, open, save, list
and forget) and eight skills that tell the agent when to use them, including a standup, a weekly digest and the timeline
of a decision.

## Install

You need an Agent Park account (https://agentpark.si).

```
gemini extensions install https://github.com/spinabot/agentpark-gemini
```

Restart Gemini CLI. Qwen Code takes the same extension: `qwen extensions install spinabot/agentpark-gemini`.

## Sign in

In Gemini CLI, run `/mcp auth agentpark` and sign in on agentpark.si, choosing the workspace. Only ever sign in on
agentpark.si.

## What it runs, sends and stores

- **Runs**: nothing on your computer. This package holds settings and instructions only: no program, no script, no hook.
- **Connects to**: one address, `https://app.agentpark.si/mcp`, through your app's own connection. You sign in on
  agentpark.si and the app keeps the sign-in; this package holds no password, key or token.
- **Sends**: only what each request needs: the words of a search, the id of an item to open or forget, and the text you
  ask it to save. Never the rest of your conversation or your files.
- **Stores**: what you ask it to save, private to you in your Agent Park workspace until you forget it. It refuses to save
  passwords, keys and other secrets it recognises.

If you installed Agent Park's coding plugin from agentpark.si, it already brings these tools: keep one of the two.

## Licence

MIT, in [LICENSE](LICENSE). The licence covers these files; it gives no right to the Agent Park or Spinabot names or
logos.

Agent Park: https://agentpark.si. Privacy Policy: https://agentpark.si/privacy. Terms: https://agentpark.si/terms.
Support: https://agentpark.si/support.
