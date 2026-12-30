# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

GitHub webhook receiver on Vercel Functions: verify signature → format event → post a card to a Lark (Feishu) group.

The repo name, `README.md`, `lib/sendMsg.js` and the `TG_*` env vars are leftovers from the original Telegram version. The live sender is `lib/sendLark.js`, which the handlers import under the name `sendMsg`.

## Commands

There is no build, lint or test script. Check message formatting locally, without sending:

```sh
node -e 'require("./lib/eventSwitch").eventSwitch("ping",{repository:{full_name:"o/r",html_url:"https://x"},sender:{},zen:"hi"}).then(console.log)'
```

Run the endpoints with `vercel dev`. Keep `package-lock.json` untracked: it was removed from the repo on purpose, and `npm install` regenerates it.

## Endpoints (`api/`)

- Each file is one endpoint (`/core` → `api/core.js`, `/` → `api/index.js`) feeding one Lark chat. GitHub repos pick their chat by which URL their webhook points at.
- The handlers are deliberate copies that differ only in the `type` passed to `sendMsg.sendMsg(Msg, type)`. Apply any handler change to every file in `api/`.
- To add a chat, copy a handler, change `type`, and set `LARK_WEBHOOK_URL_<TYPE>` in Vercel. `sendLark.js` derives the variable name from `type`; `index.js` passes none and uses `LARK_WEBHOOK_URL`.
- Two failures escape the handlers as unhandled rejections instead of a clean response: Lark never answering (network error or unset URL, so `err.response` is undefined inside the `.catch`), and a payload without `repository` (e.g. organization-level hooks), which makes `eventSwitch` throw.

## Signature verification (`lib/verifyWebhook.js`)

- Signatures are checked only when `PROD=true`; any other value accepts every request.
- The HMAC covers `JSON.stringify(req.body)` rather than the raw bytes, so the GitHub webhook must use content type `application/json`.

## Messages (`lib/eventSwitch.js` → `lib/sendLark.js`)

- The two files are coupled by line position: `sendLark.js` builds the card title from lines 4 and 2 of the string `eventSwitch.js` returns (`Type:` / `From:` / blank / event line). Change them together.
- A falsy message means "skip": the handler answers 201 without calling Lark. This covers unhandled event types and any payload with `created` or `deleted` set, so a push that creates or deletes a branch is announced only by the separate `create` / `delete` event.
