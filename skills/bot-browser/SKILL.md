---
name: bot-browser
description: Use the bot's own real Chrome — a dedicated, permanent profile where the user already signed in by hand (Google/Gmail, ChatGPT, X, etc.) — to read or operate websites with their sessions, via agent-browser (CDP) and agent-desktop (OS accessibility) on the same window. Fire when a task needs a logged-in site ("check my Gmail", "open ChatGPT", "read my X bookmarks", "use the bot browser"), when there's no API but there is a real session, or when a page blocks automation and needs a real browser. Not for the user's personal Chrome profile, and never for typing or reading credentials.
metadata:
  version: "0.1.0"
---

# bot-browser — the agent's own Chrome

A real Google Chrome (not Chromium for Testing, no `--enable-automation`,
`navigator.webdriver` is false) with its own permanent profile at
`~/.bot-browser/profile`. Sessions live there and survive restarts. CDP
listens on `127.0.0.1:9333`.

If the `bot-browser` MCP server is connected, prefer its tools (`open`,
`snapshot`, `read`, `click`, `fill`, `download`, `request_login`,
`desktop_snapshot`...). Otherwise use the CLI below.

## Start / check

```bash
bot-browser status            # running? open tabs
bot-browser start [urls...]   # starts if needed (idempotent)
bot-browser login [urls...]   # opens login pages for the USER to sign in by hand
bot-browser show | hide        # bring the window to the front / hide it again
bot-browser stop | restart
```

Before opening a URL, read `~/.bot-browser/config.json`: never open anything
matching `blockedUrls` (the MCP server enforces it; with the CLI it's on you).

## Web: agent-browser over CDP

```bash
agent-browser --session bot connect 9333
agent-browser --session bot open https://mail.google.com
agent-browser --session bot snapshot -i
agent-browser --session bot get title
agent-browser --session bot close     # drops the connection; the bot's Chrome keeps running
```

Always `--session bot` and `connect` first: without it agent-browser launches
its own throwaway browser with none of the sessions.

## Window: agent-desktop over accessibility

For Chrome's own UI, native dialogs, permission prompts, file pickers, or
sites that misbehave under CDP. The user's personal Chrome has the same app
name, so **always target the bot's window by pid**:

```bash
P=$(bot-browser pid)
agent-desktop list-windows --app "Google Chrome"     # pick the id whose "pid" is $P
agent-desktop snapshot --app "Google Chrome" --window-id w-XXXX -i --compact
agent-desktop click @<snapshot>:eN                   # then verify with a new snapshot
```

Run `agent-desktop skills get desktop` once per session. Headless by default;
`--headed` only if the user allows physical input.

## Downloads

- To a chosen folder: `agent-browser --session bot download <sel|@ref> <path>`.
- After one `download`, **every** download in that CDP session goes to that
  folder with a GUID name. `agent-browser --session bot close` resets it and
  downloads go back to `~/Downloads` (the MCP `download` tool does this for you).

## Gotchas

- `eval` runs in the page's global scope: wrap code in `(()=>{ ... })()` or a
  second run fails with "Identifier already declared".
- agent-desktop on huge pages fails with "RefMap exceeds 1MB": use
  `--skeleton`, `--max-depth` or `--root @ref`.
- `agent-desktop screenshot --app "Google Chrome"` is ambiguous when the user's
  Chrome is open too: pass `--window-id`.
- ChatGPT: the composer is the textbox "Ask ChatGPT"; `fill` then `press Enter`.
  An image is done when `[data-testid=stop-button]` is gone and an
  `img[alt^="Generated image"]` exists (1–2 min). Download it from the image
  viewer's "Download" button.
- ChatGPT: in a fresh chat `press Enter` sometimes does not send; click the send button with `eval` (`element.click()`). Two agents sharing `--session bot` end up typing into each other's tab: give each job its own session name (`--session <job>`) on the same port 9333.
- Parallel agents with separate `--session` names still share the browser's active tab: one agent's commands can land in another's tab (text typed into the wrong ChatGPT chat). Pin your tab with `tab <targetId>` before every command, send each prompt in one step, and check the URL and attachments before sending.
- ChatGPT shares the new-chat draft (text and attachments) across tabs: clear the composer and remove stray files before sending. Generated images are not always `alt="Generated image"`; pick the large `img` inside `main` instead.
- ChatGPT attachments: `upload` to the *last* `input[type=file]` that is
  `multiple` with no `accept` (the others belong to other widgets and silently
  do nothing). The composer's "Remove <file>" buttons are hover-only: click them
  with `eval` (`b.click()`). The "Power" slider in the model menu changes the
  model under "Default"; pick the model in "Select model" first, then the
  slider sets only effort. "Branch in new chat" is under the turn's "More actions".
- ChatGPT history: the sidebar only renders ~13 recent chats and scrolling does not load more;
  use global search (magnifier at the top of the open sidebar, then type) and read
  `main.innerText` of each chat (`[data-message-author-role]` is empty). Long chats
  load older turns lazily: scroll the main scroller to top until the length stops growing.
- X: `/i/bookmarks` redirects to `/i/history` (tabs "Guardados/Bookmarks" and
  "Likes"). Opening the home timeline marks tweets as seen for the user; go
  straight to bookmarks, profiles or status URLs.
- X videos: the player requests a public `.m3u8` from `video.twimg.com`
  (`agent-browser network requests --filter video.twimg.com`); match it to the
  main tweet by the video id in the `<video>` poster and `ffmpeg -i <m3u8> -c
  copy out.mp4`. No cookies needed.

- ChatGPT (nov 2026): `#prompt-textarea` and `[data-testid=send-button]` may be missing; use `[contenteditable=true]` and `button[aria-label=Send]`. `fill` APPENDS to a leftover new-chat draft, so before each prompt clear it with `eval` (`t.focus(); document.execCommand("selectAll"); document.execCommand("delete")`) and check `innerText.length` matches your prompt before sending.
- ChatGPT "Work" mode: it is the Chat/Work segmented toggle above the composer (`button[aria-pressed]` with text "Work"), not in the model menu or "+". A CDP ref click only opens its tooltip; click it with `eval` and check `aria-pressed="true"` (placeholder turns "Work with ChatGPT"). It stays on for the next new chat.
- ChatGPT images: the thread only renders the images of its visible turns; every image of the chat (also older ones) is in the right-side "Outputs" panel ("Show N more"). Grab them with `eval` fetching each `img.src` blob into a canvas `toDataURL`.
- X profile tabs (`/with_replies`, posts) can stop paginating at ~10 items no matter how you scroll; search (`from:<user> word`) does not index replies either. Ask the user for the status URL.
- Google Cloud console: many CDP clicks (ref or `mouse`) are silently ignored and `cfc-select` dropdowns won't open; `eval` with `element.click()` works (also on `[role=option]`), and prefer `gcloud` when a command exists. `download` of "Descargar JSON" failed with os error 35.
- Search Console: `fill` in the "Inspeccionar cualquier URL" box never submits and the onboarding popups cover inputs; click the box, `keyboard type` the URL, `press Enter`. On a domain property (`sc-domain:`) the sitemap field needs the full URL (`https://site/sitemap.xml`), a bare `sitemap.xml` gives "Dirección de sitemap no válida".
- TinyLaunch: "Schedule Free Launch" opens a full-screen "Last chance to upgrade" modal; the launch is only saved after clicking "Continue with free launch" there (Close discards it). Date cards often ignore the first CDP click; `element.click()` via `eval` works.
- Google Drive (nov 2026): CDP clicks on "Nuevo" and row actions are ignored; open menus by dispatching pointerdown/mousedown/pointerup/mouseup/click via `eval`. To upload, override `HTMLInputElement.prototype.click` to capture the file input Drive creates for "Subir archivo" (give it an id, append it to body), then `upload "#id" <file>`. The share dialog still did not open this way: ask the user to set "Cualquier persona con el enlace".
- LinkedIn messaging (dic 2026): CDP clicks on "Send" (ref or `button.msg-form__send-button`) are silently ignored; after `fill` in the composer, `press Enter` sends. Check the composer is empty and the message shows in the thread.

- `agent-browser tab <CDP id>` fails ("No tab with label"): tabs are labelled `t1`, `t2`… Run `tab` first, pick the label by URL, then `tab tN`; otherwise `open` navigates whatever tab is active (dic 2026: it replaced a ChatGPT chat).
- Google Tasks (dic 2026): the page's `innerText` skips the tasks; read `textContent` of `[role=listitem]` (full text plus notes; completed ones show "No completada").

## Rules

- **Read by default.** Sending, posting, buying, deleting, or changing account
  data needs the user's explicit OK for that action.
- **Credentials are typed by the user in the window.** If a page asks for a
  password, 2FA code or captcha: stop, open it with `bot-browser login <url>`
  (or the `request_login` tool), tell the user which tab, and wait. Never ask
  for a password in chat, never type it, never screenshot a login form.
- **Never read, print, copy or export cookies, tokens or saved passwords**, and
  never copy the profile. No `state save`, no cookie export.
- Never touch the user's personal Chrome window (other pid).
- **It runs hidden on macOS** so it never steals the user's focus while they
  type. Everything keeps working hidden (open, click, read, screenshot). Only
  `login` / `request_login` / `show` bring it to the front; call `hide` (or
  `bot-browser hide`) once the user is done. Opening a NEW tab un-hides
  Chrome, so navigate the current tab (`open`) instead of creating tabs.
  agent-desktop only lists visible windows: `show` before using it.
- Snapshots and screenshots can contain private mail and chats: keep them out
  of commits, PRs and public places.

## Keep this skill improving

When you hit a trap that is not written here (a redirect, a selector that
changed, a flag that behaves differently, a step that fails), fix the run and
then add one line to **Gotchas** with the symptom and the fix, and commit it in
this skill's repo with a short message. Do not rewrite sections, do not add
anything you did not verify in the run, and never write private content
(mail, chats, posts, cookies) into the skill.
