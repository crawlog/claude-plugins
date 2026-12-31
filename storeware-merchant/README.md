# Storeware for Claude

Run your [Storeware](https://storeware.ai) shop by talking to Claude. Ask what needs doing today, fix weak product pages, see what shoppers ask for, plan a sale, or set up a new shop.

## Install

In Claude Code:

```bash
claude plugin marketplace add storeware-ai/claude-plugins
```

```bash
claude plugin install storeware-merchant@storeware
```

Then type `/mcp`, choose `storeware` and sign in. You pick the shop, and whether Claude may change things. When that is off, Claude can only read and suggest.

## What you can ask

| Ask                                                     | Skill            |
| ------------------------------------------------------- | ---------------- |
| "What does my shop need today?"                         | `today`          |
| "Which product pages are weakest? Fix the worst three." | `fix-products`   |
| "How do people find my shop, and what should I write?"  | `get-found`      |
| "Plan a spring sale for my candles."                    | `write-campaign` |
| "What is left before I can open?"                       | `set-up-shop`    |

## What it cannot do

Claude cannot publish, delete, take payments, send an email to your customers or open your shop. You do those yourself in the [admin](https://app.storeware.ai).

You can end the connection at any time, on the Access keys screen in your shop's Settings.

## Privacy

The plugin holds no data of its own. Claude asks Storeware for what your question needs, using the connection you approved. See the [privacy policy](https://storeware.ai/legal/privacy) and [terms](https://storeware.ai/legal/terms). For help, [write to us](https://storeware.ai/contact).
