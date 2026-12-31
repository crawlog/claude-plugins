---
name: test-app
description: Runs a Storeware app on a development store with sample products, test orders and signed events, and finds out why something did not arrive. Use when someone wants to try, check or debug a Storeware app.
---

# Trying an app

Everything here happens on a development store. It never opens to shoppers and no money moves.

Always type the whole name, `npx @storeware/cli`. Its own messages shorten it to `storeware`, which only works where it is already installed. Never put the short name after `npx`.

If a tool says it needs a sign-in, ask the person to run `npx @storeware/cli login` in their own terminal and approve the code in the admin. With no account yet, `npx @storeware/cli login --signup` makes a developer account and a development store. Never ask for a password, a token or the code itself.

## Steps

1. Call `validate` and fix what it lists.
2. Settle which development store to use. `npx @storeware/cli store list` shows them, and `store_create` makes one when there is none. Pass its handle as `store` in every call below, or the call goes to the newest one, which may hold other work.
3. The person runs the app in their own terminal and leaves it running: `npx @storeware/cli app dev --store <handle> -- npm run dev`. It opens a tunnel, installs the app on the store, and prints a link to its home. A hosted app has no local server, so it is sent with a release instead. See the `ship-app` skill.
4. Ask the person to open that link once, and wait until they have. Opening it hands the app this store's keys. Until then it can answer every event with 401.
5. Call `store_seed` for sample products and customers. Adding none means the store already has them.
6. Call `test_order`. Set `paid` to follow it with a paid event, or set `pay` to try how a payment can end: `approve`, `decline`, `needs_action` or `error`.
7. Call `webhook_trigger` with an event the manifest lists, and read how the app answered.
8. Call `preflight` for the checks a review runs.

## When something did not work

- **Every event answered 401.** The app holds no keys for this store. Open its link again, then send the event again. An app that keeps installations in memory needs this after each restart.
- **One signature that does not verify.** The body was read or changed before the SDK saw it, or the secret is an old one.
- **No event arrived.** Check the event is in the manifest, that a scope covers it, and that the app is still running.
- **It worked, then forgot the shop.** Installations are kept in memory until you give the app a store over a database.
- **Anything else.** `npx @storeware/cli app logs --failed` lists the calls the app made to Storeware that failed. For events sent to the app, read its own terminal.

Fix the cause and run the same step again. Say what you ran and what it answered. Do not call something working that you have not seen work.
