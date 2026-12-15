# Changelog

## 1.1.4

- Restore dashboard, Files, and chat requests on DSH 0.3 by using the authenticated owner supplied by the HTTP carrier.

## 1.1.3

- Supports DSH `^0.3.0-rc.2`; the native executor row now mounts `@deepseek-ai/dsh-tool-registry-native`, the renamed package.

## 1.1.2

- Nothing is printed while a folder appends its remaining pages; the list filling in is the progress. An empty folder still says **Loading…** once.


## 1.1.1

- A folder that is still fetching its remaining pages says **Loading…** instead of **Refreshing…**; only the page's Refresh button refreshes.


## 1.1.0

- The Files explorer now fills the window instead of stopping halfway, and the file preview scrolls inside the page rather than growing past it.
- Folders load themselves: no **Load more** button. An open folder keeps fetching until it is complete (up to 1,000 entries), with 100 entries per request instead of 50.


## 1.0.1

- The file explorer now lists hidden entries (`.config`, `.local`, `.ssh`, …), dimmed like an editor's explorer. The credential-name filter still applies inside them: `id_*`, `known_hosts`, `.env`, `*.pem` and similar stay invisible, and a scope whose path contains one of those names is still refused.


## 1.0.0 — first public release

- **Oracle** sidebar page: on-demand SSH snapshot with CPU usage, load average, memory and disk charts, colored by pressure and refreshed only when asked.
- **Files** explorer: VS Code-style folder tree with lazy folder loading, bounded pagination, and plain-text previews. Read-only, filtered, scoped to a chosen absolute directory, defaulting to `/home/ubuntu`.
- **Chat** with a dedicated agent: bounded snapshot tool plus a shell command runner (`oracle_exec`) that returns exit code, stdout and stderr, with a 32 KiB per-stream cap, adjustable deadline, and a short refusal list for machine-destroying commands.
- Oracle chats group under their own **Oracle** workspace; the newest transcript is resumed after a Harness restart, and **New chat** starts a fresh one.
- No background work: every action is one SSH process that ends with it. No polling, no tunnel, no heartbeat, no idle socket.
- Authenticated Host routes behind the Harness connection fence; the tool set, not a browser connection, is the permission boundary.
