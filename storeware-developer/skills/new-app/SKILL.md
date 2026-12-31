---
name: new-app
description: Starts a Storeware app, or adds a feature to one, such as webhooks, an admin panel, a storefront block, a checkout function or an assistant tool. Use when someone wants to build for Storeware shops or works in a folder with storeware.app.toml.
---

# Building a Storeware app

An app is a service plus `storeware.app.toml`, the manifest that says what it may reach. Storeware reads only the manifest.

## Look things up

Do not write a manifest key, an event name, a scope or an API path from memory.

- `search_docs`, then `read_docs_page`, for how something works.
- `manifest_schema` for every key the manifest takes.
- `api_operation` for a call's path, parameters, body, answer and scopes.

## Starting one

Always type the whole name, `npx @storeware/cli`. Its own messages shorten it to `storeware`, which only works where it is already installed. Never put the short name after `npx`.

1. Ask what the app should do for a shop, and who will host it. Suggest a template:
   - `node`: plain JavaScript, nothing to build
   - `typescript`: TypeScript on Hono
   - `react-router` or `nextjs`: comes with a home inside the admin
   - `hosted`: Storeware runs it, with no server of theirs. In beta
2. Run `npx @storeware/cli init my-app --template node` with their name and template, then `npm install` in the new folder.
3. Read the `AGENTS.md` it wrote before changing anything. It has that template's commands and layout.
4. An app that exists on Shopify can start from its own settings file: `npx @storeware/cli app import-shopify`.

## Adding to one

1. Read `storeware.app.toml` and `AGENTS.md`.
2. Find the docs page for the feature and follow it.
3. Change the manifest and the code together, then call `validate`.
4. Run the app's own type check and build.

## Rules that save a day

- Pass the raw request to the SDK and let it check the signature. Never parse the body first, and never remove a check that fails.
- Ask for the fewest scopes. Every event needs a scope that reads the same data, and `validate` says which.
- The client secret and each shop's tokens stay on the server. They never reach a browser, a log or this conversation.
- Installations start out kept in memory. Before shipping, give the app a store over a database.
- Answer a webhook with a 2xx within a few seconds, and do slow work afterwards.

Then use the `test-app` skill to see it run.
