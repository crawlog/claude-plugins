<!--
  This repository is generated from the Storeware monorepo, where this package
  is developed at integrations/claude. It is a published artefact rather than the
  working copy, so a change made here is lost on the next release.

  Issues are read and very welcome. If you want to send a patch, open an issue
  first and we will point you at how it lands upstream -- that is a real answer
  rather than a deflection, and it saves you an afternoon of work on a tree that
  is overwritten.
-->

# Storeware plugins for Claude

[Storeware](https://storeware.ai)'s own plugins for Claude. Crawlog LLC is the company that makes Storeware.

| Plugin                                       | For         | What it does                                                                                            |
| -------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------- |
| [`storeware-merchant`](storeware-merchant)   | Shop owners | Run your shop: what needs doing today, better product pages, being found, offers, and setting a shop up |
| [`storeware-developer`](storeware-developer) | Developers  | Build apps and themes: the docs, a development store, test orders, the review checks and releases       |
| [`storeware-shopping`](storeware-shopping)   | Shoppers    | Shop at a Storeware shop: search, compare, ask about delivery and returns, and get a basket link        |

## Install

In Claude Code, add this repository once:

```bash
claude plugin marketplace add crawlog/claude-plugins
```

Then install the one you want:

```bash
claude plugin install storeware-merchant@storeware
```

After installing this one, type `/mcp`, choose `storeware` and sign in.

```bash
claude plugin install storeware-developer@storeware
```

```bash
claude plugin install storeware-shopping@storeware
```

Each plugin is a folder of plain text: a few instructions for Claude and the address of a Storeware server. No plugin here runs hooks.

Licensed under Apache-2.0.
