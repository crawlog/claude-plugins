# Storeware for developers, for Claude

Build [Storeware](https://storeware.ai) apps and themes with Claude. It reads the docs instead of guessing, makes a development store, places test orders, runs the review checks and sends a release when you say so.

## Install

You need Node 20 or later. In Claude Code:

```bash
claude plugin marketplace add storeware-ai/claude-plugins
```

```bash
claude plugin install storeware-developer@storeware
```

Start Claude Code in your app's folder. The docs work straight away. For the rest, sign in once:

```bash
npx @storeware/cli login
```

The tools run on your own computer, so they work in Claude Code, and not in a chat on claude.ai.

## What you can ask

| Ask                                               | Skill         |
| ------------------------------------------------- | ------------- |
| "Make an app that tags big orders."               | `new-app`     |
| "Place a test order and see if my webhook works." | `test-app`    |
| "Is this ready to ship?"                          | `ship-app`    |
| "Design a theme for a small bakery."              | `build-theme` |

Claude asks before each release, before merchants can install it, and before anything goes to a reviewer.

## Privacy

The tools call Storeware with the sign-in you approved, which reaches your apps and your development stores. See the [privacy policy](https://storeware.ai/legal/privacy) and the [developer terms](https://storeware.ai/legal/developer-terms). For help, [write to us](https://storeware.ai/contact).
