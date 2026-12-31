# Storeware Shopping for Claude

Shop at a [Storeware](https://storeware.ai) shop by talking to Claude. Say what you need, see what fits and what does not, ask about delivery and returns, and get a link with your basket ready. You pay on the shop's own site.

## Install

In Claude Code:

```bash
claude plugin marketplace add storeware-ai/claude-plugins
```

```bash
claude plugin install storeware-shopping@storeware
```

There is nothing to sign in to.

## What you can ask

Name the shop, and say what you want. To try it, use our demo shop, which takes no real money:

- "At orelle.mystoreware.com, find me a warm jumper under $300."
- "Compare the two best ones for someone who travels a lot."
- "How long does delivery take, and can I send it back?"
- "Give me a link with the warmer one in my basket, in a medium."

The skill is called `shop`.

## What it cannot do

Claude cannot place an order, pay, or see your orders. It works at Storeware shops that are open and that take shopping from an assistant. It looks at one shop at a time, the one you name.

## Privacy

There is no account, and the plugin holds no data of its own. The shop you name receives your searches and questions, without your name, so it can see what people look for. See the [privacy policy](https://storeware.ai/legal/privacy) and [terms](https://storeware.ai/legal/terms). For help, [write to us](https://storeware.ai/contact).
