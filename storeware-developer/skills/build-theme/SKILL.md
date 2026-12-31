---
name: build-theme
description: Makes or changes a Storeware theme, the theme.json file that sets a shop's colours, type and page layouts, and prepares one to sell. Use when someone wants to design a Storeware shop front or works on a theme.json.
---

# Building a theme

A theme is data, not code. `theme.json` holds colours, type and an ordered list of bands for each page. Nothing in it runs, so never add a script or a template language.

## Look things up

Call `read_docs_page` for `/themes/reference/sections` and `/themes/reference/tokens`, the bands, settings and tokens a file may use. Use `search_docs` for anything else. A name that is not in the reference is refused.

## Steps

1. Start with `npx @storeware/cli theme init my-theme`, or bring down the shop's own look with `npx @storeware/cli theme pull`. Use a new folder, so nothing is written over.
2. Agree the direction with the person first: who the shop is for, three words for how it should feel, and the pages that matter.
3. Change the tokens, then the bands. Check that text reads clearly on every background, and that the page works on a phone.
4. Run `npx @storeware/cli theme validate` after each round. It needs no sign-in.
5. `npx @storeware/cli theme push` sends it to the shop's draft, and `npx @storeware/cli theme preview` prints a link to look at. Shoppers see nothing yet. A push replaces the draft that is there, so ask first.
6. `npx @storeware/cli theme publish --yes` is the one step a shopper sees. **Only run it after the person has looked at the preview and said yes.**

Always type the whole name, `npx @storeware/cli`. Its own messages shorten it to `storeware`, which only works where it is already installed. Never put the short name after `npx`.

If a tool says it needs a sign-in, ask the person to run `npx @storeware/cli login` in their own terminal and approve the code in the admin. With no account yet, `npx @storeware/cli login --signup` makes a developer account and a development store. Never ask for a password, a token or the code itself.

## Selling one

1. Read the docs page on selling a theme with `read_docs_page`. Some bands are refused in a theme for sale, because only the shop itself can fill them in truthfully.
2. `npx @storeware/cli theme release ./my-theme --listing my-theme --check` runs the checks and sends nothing.
3. Releasing for real puts it in front of every shop, and a released version cannot be changed. Get a yes, and leave the price to the person.

Use words and pictures the person owns or may use. Do not copy another shop's design.
