# Helmley for Claude

[Helmley](https://helmley.com) is where adults learn a practical subject all the way through, step by step, with an AI of their choice as their professor. Each course has free videos and readings chosen for each step, exercises, a test at each camp, and a plan made for the learner.

## What the plugin adds

- **Helmley's connector**, at `https://helmley.com/mcp`. Through it Claude reads your course, your progress, the course's news and the study notes you share, sends you plans, and keeps notes about your learning.
- **A professor skill**, which tells Claude how to be your Helmley professor: read Helmley's professor brief at the start of every conversation and follow it, check where you are before it answers, and send changes to your course as a plan that waits on your Today page until you apply it.

## Install it in Claude Code

```
/plugin marketplace add Unconventionalists/helmley-claude-plugin
/plugin install helmley@helmley
```

Then run `/mcp`, choose Helmley's server and sign in.

## In claude.ai and the Claude desktop app

Helmley's connector is in Claude's connectors directory: add it there and sign in. The plugin points at the same address, so if you have both, Claude sees one set of Helmley's tools, not two.

## Signing in and your data

You sign in with your Helmley account, through Helmley's own sign-in (OAuth); Claude never sees your password. The connection reaches only your own learning. The plugin itself runs no code and stores nothing: Claude sends and reads your Helmley data only at `https://helmley.com/mcp`. You can see and delete the notes kept about you on your profile in Helmley. How Helmley handles your data is in its [privacy policy](https://helmley.com/privacy).

## Help

For help, go to [helmley.com](https://helmley.com).
