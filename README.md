# Connect Claude Duet to Claude Code and Claude Chat

Claude Duet can read your Claude Code sessions and Claude chats, and send prompts to Claude Code. You don't need a custom MCP server, only the short setup below.

| Connect to  | What to do                                                                        |
| ----------- | --------------------------------------------------------------------------------- |
| Claude Code | Run `/remote-control` in your session                                             |
| Claude Chat | Turn on **Search and reference chats** in claude.ai, under Settings > Your Claude |

## Before you start

- Use the same Claude account for Duet, Claude Code and Claude Chat.
- Remote Control needs a paid Claude plan (Pro, Max, Ultra, Team or Enterprise). API keys don't work.
- On Team and Enterprise, an Owner must first enable Remote Control in the admin settings.

## Connect Claude Code

In a Claude Code session that is already open, run:

```text
/remote-control
```

Or start a new session with Remote Control already on, from a terminal in your project folder:

```bash
claude --remote-control
```

Keep Claude Code running. If you close it, the session goes offline.

Once Remote Control is on, you can also open the session from Claude Code on the web and the Claude mobile app.

To disconnect, run `/remote-control` again and choose to disconnect.

## Test it

To test Claude Code, ask Duet:

> e.g. What was I working on in my Claude Code session?

> e.g. In my Claude Code session, send this message: "Write a plan for adding tests."

Duet sends the prompt and tells you when Claude Code has finished. The prompt and the reply also appear in the Claude Code session itself.

To test Claude Chat, ask Duet:

> e.g. Summarize what I discussed in my chats today.

## Troubleshooting

| Problem                                     | Try this                                                                    |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| Duet can't see your Claude Code session     | Check that Claude Code is running, Remote Control is on, and the account is the same |
| Remote Control won't connect in Claude Code | Run `/login` and sign in with your Claude account, not an API key           |
| Duet can't see your chats                   | Check that **Search and reference chats** is on in Claude's settings        |

## About this guide

Tested on Linux with the Claude Code CLI on December 23, 2026. These features may change, so see the [official Remote Control docs](https://code.claude.com/docs/en/remote-control) for the latest details.
