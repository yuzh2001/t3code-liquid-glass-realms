# Liquid Glass + Realms Custom Frontend for T3 Code

An unofficial, web-UI-only custom frontend for [T3 Code](https://github.com/pingdotgg/t3code) that combines **Liquid Glass** visuals, **Realms & Virtual Folders** sidebar organization, **nested GTD staging/vault shelves**, and **per-thread speed & cache-hit stats** — rebased/merged onto upstream `v0.1.18-nightly.20261225.6774`.

Runs directly on top of the stock T3 Code desktop app and server via **View → Use Custom Frontend…** with zero backend modifications.

---

## Credits & Upstreams

This project stands on the shoulders of two awesome community custom frontends (plus a lightweight stats patch) and upstream T3 Code:

- **[Liquid Glass Frontend (`AllenReder/t3code-liquid-glass-frontend`)](https://github.com/AllenReder/t3code-liquid-glass-frontend)** by [@AllenReder](https://github.com/AllenReder) ([T3 Swap listing](https://t3swap.vercel.app/f/liquid-glass.md)) — the entire liquid-glass visual layer, glass inputs/buttons/cards/popups, `GlideThumb` animated highlight, model picker & effort band redesign, and dark graphite palette.
- **[Realms & Virtual Folders (`gsemet/g3code`)](https://github.com/gsemet/g3code/tree/custom-ui)** by [@gsemet](https://github.com/gsemet) ([T3 Swap listing](https://t3swap.vercel.app/f/g3code-realms.md)) — Realms project workspaces, Virtual Folders tree organization, per-thread folder overrides, notification scoping, and Settings → Labs toggles.
- **[Speed & Cache Rate per Thread](https://t3swap.vercel.app/f/speed-and-cache.md)** by [@nihar5hah](https://github.com/nihar5hah) ([T3 Swap](https://github.com/nihar5hah/t3swap)) — live output token speed (`tok/s`) and prompt cache hit rate in the Thread Details card.
- **[T3 Code (`pingdotgg/t3code`)](https://github.com/pingdotgg/t3code)** — the upstream open-source control plane for coding agents (MIT licensed; see [TRADEMARK.md](./TRADEMARK.md) for trademark terms).

---

## What's Included

### 1. From Upstreams
- **Liquid Glass UI** (synced through PR #77): translucent glass surfaces, WebGL liquid glass capture optimization during scrolling/streaming, turn backdrop cards over wallpaper, chat header blur fade, right-panel wallpaper readability presets, animated Thread Details height transitions, grouped glass chat actions, inline effort indicators, `GlideThumb` selection thumb, live context menu glass, and dark graphite palette.
- **Realms & Virtual Folders + G3Code Labs** (synced through `main` Dec 18, excluding external Markdown Studio tarball):
  - Named Realms & Virtual Folders tree with local device persistence (`Settings → Labs`).
  - **Conversation Resources Bubble**: quick-access bubble for files, HTML renders, and saved links attached to a thread (`Settings → Labs`).
  - **Highlighted Pinned Threads & Custom Icons**: highlight pinned rows and assign custom icons per pinned thread (`Settings → Labs`).
  - **Project Instructions for New Threads**: per-project or global instructions automatically attached to the first message of new threads (`Settings → Labs` / `Projects`).
  - **Pinned Integrated Browser Tabs**: pin right-panel browser tabs so they reopen automatically after restarts.
- **Speed & Cache Stats**: per-thread generation speed (`tok/s`) and prompt-cache hit percentage under **Thread details → Context** (Claude, Codex, OpenCode, Antigravity).
- **Latest T3 Code (`v0.1.18-nightly.20261225.6774`)**: includes all recent upstream features such as built-in GitHub Copilot, Live tool calls, HTML preview text citations & side chats, cross-environment settings/access controls, direct LAN/Tailscale connections, and worktree storage cleanup.

### 2. Additional Customizations in This Fusion
- **Nested GTD Shelves per Project (`···` Staging → `···` Vault)**:
  - Keep threads inside their project without clicking Settle: active sessions sit directly below the project header, with a collapsible `···` **Staging** shelf (and a nested `···` **Vault** shelf inside it) above them.
  - Empty shelves stay hidden until you drag a thread in that project, at which point drop targets appear automatically. Also switchable from the thread right-click menu (**Shelf → Active / Staging / Vault**).
  - Idle shelved threads stay out of the bottom Inbox, while threads needing approval or user input still surface and auto-expand when located.
- **Persistent 3-Column Realms Status Matrix**:
  - Realms header displays aligned **Done / Working / Waiting** columns (`已完成 / 进行中 / 等待`) that remain visible when a Realm is selected or hovered.
  - Removed the hover edit pencil (editing is via right-click menu) and visually separated **All projects** from user-created Realms with a distinct grid icon and divider.
- **Native T3 Icon Picker for Realms**:
  - Reuses T3 Code's native `ProjectIconPickerDialog` (Lucide icons + colors, Emoji, Monogram) when creating/editing a Realm or via right-click → **Change icon…**.
- **Virtual Folders Ergonomics & Fixes**:
  - Default sorting by displayed thread activity timestamp descending (newest on top), with per-project auto-collapse past 6 threads (**Show more / Show less**).
  - Compact status-dot gutter (warning / error / working / unread done / idle) replacing excess left indentation, and active-only project/folder status badges (idle read threads no longer light up green).
  - Typography hierarchy where Realm / Folder / Project headers scale above session rows.
  - `GlideThumb` `MutationObserver` observes nested subtrees (`subtree: true`) so the active highlight pill stays aligned when a new message reorders rows inside a Virtual Folder.

---

## Build & Install

Requires Node.js and [Vite+ (`vp`)](https://viteplus.dev/).

```bash
git clone https://github.com/yuzh2001/t3code-liquid-glass-realms.git
cd t3code-liquid-glass-realms

# Install dependencies
vp i

# Typecheck & run custom unit tests
./node_modules/.bin/effect-tsgo tsc -p apps/web/tsconfig.json --noEmit
(cd apps/web && vp test run src/lib/realms.test.ts src/components/chat/tokenStats.test.ts)

# Build the custom frontend bundle
(cd apps/web && vp build)
```

Then in **T3 Code Desktop**:
1. Open **View → Use Custom Frontend…**
2. Select `<repo-path>/apps/web/dist` and click **Trust and Use**.
3. Enable **Realms** and/or **Virtual Folders** under **Settings → Labs**.

To switch back to the official UI at any time: **View → Restore Bundled Frontend**.

---

## Keeping Up to Date with Upstream T3 Code

```bash
git remote add upstream https://github.com/pingdotgg/t3code.git
git fetch upstream tag v<new-version> --no-tags
git merge v<new-version>
vp i
(cd apps/web && vp build)
```

---

## License & Disclaimer

Source code is licensed under the [MIT License](./LICENSE), inherited from [pingdotgg/t3code](https://github.com/pingdotgg/t3code). This is an independent community custom frontend and is not affiliated with or endorsed by Ping Labs / T3 Code.
