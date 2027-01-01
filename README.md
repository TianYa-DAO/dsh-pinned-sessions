# dsh-pinned-sessions

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE)
[![DSH](https://img.shields.io/badge/DSH-0.2.x%20--%200.4.x-blue.svg)](#compatibility)
[![npm](https://img.shields.io/npm/v/dsh-pinned-sessions?color=cb3837)](https://www.npmjs.com/package/dsh-pinned-sessions)

**Never lose the session that matters.**

`dsh-pinned-sessions` is a sidebar superpower for DeepSeek Harness Web: **running** sessions, **finished-but-unread** sessions, and any session or workspace you **pin globally** stay right at the top of the workspace list — always one glance away, no more digging through dozens of conversations.

Drop it in and it just works: zero configuration, zero install-time dependencies, native look and native feel.

English | [中文](README.zh.md)

> **Found a bug or have a suggestion?** Open an [issue](https://github.com/TianYa-DAO/dsh-pinned-sessions/issues), or email [2842425998@qq.com](mailto:2842425998@qq.com).

## Why you will not want to work without it

1. **State floats to the top automatically** — sessions that are running (including parents whose child agents are still busy) and sessions that finished while you were away appear right at the top of the sidebar. No refresh, no manual sorting.
2. **Pin sessions globally** — hit "Pin globally" in any session row's "..." menu and it is nailed to the top instantly; it also stays in its own workspace group below, so you never lose your place.
3. **Pin whole workspaces globally** — the same one-click action lives in a workspace's "..." menu. A pinned workspace becomes an expandable group at the top whose sessions open right there, while its duplicate group below steps aside — a cleaner, shorter sidebar in one click.
4. **Read status at a glance** — blue pulsing dot = running, green dot = unread, hollow ring = the session open right now. No clicking required.
5. **A "..." menu on every pinned row** — Rename, Fork session, Copy session ID and Unpin globally, every bit as smooth as the shipped session rows. Rename goes through the very same sessions service the native dialog uses, so the new title lands immediately.
6. **Fold it away, lose nothing** — the little chevron on the left of the "Pinned" caption folds the group in one click. While folded, its running or unread sessions return to their state groups so a busy session is never hidden; the count stays readable and the folded state is remembered.
7. **One scrollbar with the workspace groups** — a long pinned section scrolls together with the rest of the list, all the way to the bottom, never a stuck island at the top.
8. **Native integration, theme-proof** — the session row uses the official `sidebar.workspaces.session.menu.item` slot, the workspace action uses the official `contextMenus` service, and the pinned section shares the sidebar's own scroll container. A pure client plugin styled only with `--dsw-alias-*` theme tokens, it follows light, dark and every skin automatically.
9. **Only what you should see** — archived sessions and subagent child sessions are filtered out automatically; switching to the flat list, collapsing the sidebar to the rail or opening search lets the pinned section step aside gracefully — and while it is out of sight it hides nothing below it.
10. **A switch, and memory** — Settings → General → "Pinned sessions" turns it on or off at will; every preference (switch, pinned sessions, pinned workspaces, folded state) persists automatically.

## What it looks like

Fixed order, right below the "Workspaces" header and above every workspace group:

```
sidebar
├─ Workspaces            ← the region header (search / view options / add workspace)
├─ Pinned                ← this plugin
│   ├─ Pinned 2          ← sessions pinned from their "..." menu
│   │   ● Session title…             proj
│   ├─ Running 1         ← detected automatically (including parents of busy child agents)
│   │   ● Session title…             other
│   ├─ Unread 1          ← finished while you had not opened it
│   └─ Pinned workspaces ← workspaces pinned from their "..." menu
│       ▸ proj  4
├─ Workspace group A     ← a pinned workspace folds away here automatically
└─ Workspace group B
```

| Group | Condition | Marker |
|---|---|---|
| Running | the session is running, or any of its child agents is running | blue pulsing dot |
| Unread | session status `completionUnread === true` (finished while you had not opened it) | green dot |

A session appears in one state group only, in that priority order. While the explicitly pinned group is expanded, its sessions are not repeated in the state groups — the dot on each pinned row shows the state instead; once you fold "Pinned", they return to their state groups. Rows are ordered by most recent update, and clicking a row opens that session.

## Pinning and unpinning

1. **Sessions** — the "..." menu of a session row gains "Pin globally / Unpin globally", right beside the shipped pin, rename, fork and archive rows.
2. **Workspaces** — the "..." menu of a workspace row carries the same action as a native menu item, with native ordering and keyboard behavior.
3. **Unpinning** — pinned rows and pinned workspace headers both show an `×` on hover; or simply pick "Unpin globally" from the menu again. The original group comes right back.
4. **Row menu** — the `⋯` on the right of every row offers Rename, Fork session, Copy session ID and Unpin globally; a successful copy shows a light "Session ID copied" toast.

## Settings

**Settings → General → Pinned sessions** is a one-click switch. Preferences live in the shared client store under localStorage key `dsh.pinned-sessions.prefs.v1`, so they survive refreshes and restarts.

## Install

One line on npm:

```sh
dsh plugin add dsh-pinned-sessions
```

Or use the release tarball:

```sh
dsh plugin add https://github.com/TianYa-DAO/dsh-pinned-sessions/releases/latest/download/dsh-pinned-sessions-0.3.1.tgz
```

On desktop, install it from the Plugins page. The package declares `dsh.bundle`; the profile mounts its `cordis.patch.yml` row and the client registry serves `./client.js` automatically.

## Compatibility

`engines.dsh: >=0.2.0-rc.2 <0.5.0-0` — **the whole DSH 0.2.x, 0.3.x and 0.4.x lines work out of the box**. Older builds use the compatible path automatically; newer builds (0.3 / 0.4) use the native `contextMenus` service and the new scroll container. Fully verified on DSH `0.4.0-rc.2`.

## Under the hood

1. **Pure client, zero dependencies** — `client.js` loads through the dynamic client module protocol and relies only on the platform's own `react`, `react-dom`, `@deepseek-ai/dsh-client-store` and `@deepseek-ai/dsh-client-ui-primitives`; installing it pulls no third-party npm packages.
2. **Official extension points first** — the overlay registers in `shell.overlay`, the session action uses the `sidebar.workspaces.session.menu.item` slot, the workspace action uses `contextMenus`, and pinned-workspace hiding is one tiny style rule that fails open.
3. **Structure-aware and self-healing** — a `MutationObserver` plus a 1.5 s reconciliation keeps the section in place across re-renders, mode switches and folding; anchor resolution is cached to keep steady-state overhead tiny; stale pinned ids are pruned after a 60 s grace period.
4. **Self-check coverage** — `npm test` runs the real plugin code against a stubbed module protocol and covers all three slot registrations, the workspace menu contribution, section derivation, child-agent detection, folding and dedupe rules, the rendered tree and selector names.

## License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Released under the **[MITNC-1.0](LICENSE) (MIT + No Claude License)**: MIT-style rights for everyone except Anthropic, PBC and its affiliates — free to use, copy, modify, merge, publish, distribute, sublicense and sell. The canonical text lives at [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE); the copy here only replaces the copyright holder with `TianYa-DAO`.
