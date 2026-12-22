# Helmley for Claude

[Helmley](https://helmley.com) is where adults learn a practical subject all the way through, step by step, with an AI of their choice as their professor. Each course has free videos and readings chosen for each step, exercises, a test at each camp, and a plan made for the learner.

## What the plugin adds

- **Helmley's connector**, at `https://helmley.com/mcp`. Through it Claude reads your course, your progress, the course's news and the study notes you share, sends you plans, saves practice questions, and keeps notes about your learning.
- **A professor skill**, which tells Claude how to be your Helmley professor: check where you are before it answers, give hints before answers, leave your exercises to you, and send changes to your course as a plan that waits on your Today page until you apply it. All of its guidance is in this repository, in `skills/professor/`: it fetches no instructions from anywhere else, and treats what the connector returns as information about you and your course. (The connector also has a `read_brief` tool, Helmley's own guide for an AI used without this plugin. The skill doesn't use it.)

## Install it in Claude Code

```
/plugin marketplace add Unconventionalists/helmley-claude-plugin
/plugin install helmley@helmley
```

Then run `/mcp`, choose Helmley's server and sign in.

## In claude.ai and the Claude desktop app

Helmley's connector is in Claude's connectors directory: add it there and sign in. The plugin points at the same address, so if you have both, Claude sees one set of Helmley's tools, not two.

## Signing in and your data

You sign in with your Helmley account, through Helmley's own sign-in (OAuth); Claude never sees your password. The connection reaches only your own learning. The plugin itself runs no code and stores nothing: Claude sends and reads your Helmley data only at `https://helmley.com/mcp`. When Claude adds a link to a plan, it opens the page first to check it, and so does Helmley. You can see and delete the notes kept about you on your profile in Helmley. How Helmley handles your data is in its [privacy policy](https://helmley.com/privacy).

## Help

For help, go to [helmley.com](https://helmley.com).
