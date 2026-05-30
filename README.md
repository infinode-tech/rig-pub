# Rig

**Local dev servers and AI debugging, handled.**

Rig is a premium macOS app that manages your local JavaScript and TypeScript
projects — auto-discovery, process control, `.rig` domains, and a structured CLI
built for AI agents. Works with **Node, Bun, and Deno**.

This is the **public releases & issues** repo. [Download the latest build
below](#install), or grab it from the
[**Releases**](https://github.com/infinode-tech/rig-pub/releases) page. The app
auto-updates itself after that.

- **Website:** https://rig.infinode.tech
- **Docs:** https://rig.infinode.tech/docs
- **Issues:** file them [here](https://github.com/infinode-tech/rig-pub/issues)

---

## What Rig does

You point Rig at a folder. It watches that folder, auto-discovers every project
inside, detects the framework and package manager, assigns each one a stable
port, starts and stops dev servers on demand, and routes `projectname.rig` to
the right running process — without touching port 53 or conflicting with Herd,
Valet, or any other tool.

- **Auto-discovery** — drop in a folder; every `package.json` / `deno.json`
  project shows up, and new ones appear as you create them.
- **Process control** — start, stop, restart dev servers from the app, the menu
  bar, or the CLI. Stable ports that persist across restarts and reboots.
- **`.rig` domains** — every project gets a clean hostname like
  `acme-storefront.rig` pointing at its dev server. Optional per-project HTTPS.
- **AI-first CLI** — the `rig` command emits structured JSON when piped, so
  agents can drive your dev servers and read logs without scraping a terminal.
- **Framework detection** — Next, Nest, Nuxt, Astro, Remix, CRA, Vite (React /
  Vue / Svelte / Solid), and Deno/Fresh — detected from your manifest, nothing
  to configure.

---

## Install

1. Download the latest `.dmg` from the
   [**Releases**](https://github.com/infinode-tech/rig-pub/releases/latest) page
   (Apple Silicon).
2. Open it, drag **Rig** to Applications, and launch it.
3. A short first-launch wizard sets your TLD, default package manager, and the
   folders to watch.

Full walkthrough: [Install & setup](https://rig.infinode.tech/docs/setup).

> macOS only for now. The app is signed and notarized, and updates itself
> in-place from this repo's releases.

---

## Quick start

1. **Add a folder** in the sidebar (or `rig add <path>`). Rig discovers the
   projects inside it.
2. **Start a project** from its header, the tray, or `rig start <name>`.
3. **Open it** at `http://localhost:<port>` — or enable `.rig` routing from the
   Doctor panel and use `https://<name>.rig`.

Details: [Projects & discovery](https://rig.infinode.tech/docs/projects).

---

## The CLI

`rig` mirrors everything the app does and is the primary interface for AI
agents. Install it from the setup wizard or with `rig install`.

```bash
rig list                      # all projects: name, framework, status, port
rig inspect <name>            # full detail: port, pid, memory, uptime, framework
rig start <name>              # start a dev server
rig stop <name>               # stop it
rig restart <name>            # restart it
rig open <name>               # open its URL in the browser
rig run <name> <script>       # run a package.json script / Deno task, streaming

rig logs <name>               # last 100 lines as JSON
rig logs <name> --since 5m    # only the last 5 minutes
rig logs <name> --follow      # stream new lines live, one JSON object per row

rig add <path>                # watch a folder and discover projects inside it
rig dev [path]                # discover + start a directory without watching it
rig free-port <port>          # force-quit whatever holds a port
rig doctor                    # health-check DNS, proxy, ports, permissions
rig status                    # is Rig running? system + service health
```

**Output contract:** piped or with `--json`, `rig` emits raw JSON (no ANSI).
Errors go to stderr as `{"error","code"}`. Exit codes: `0` ok · `1` general ·
`2` not found · `3` already running · `4` app not running.

Full command reference: https://rig.infinode.tech/docs/cli

---

## AI skill

Rig ships an installable skill so any AI agent learns the `rig` CLI — and can
start servers, tail logs, free stuck ports, and diagnose problems while it works
on your code. It works with Claude Code, Cursor, and any agent
[skills.sh](https://skills.sh) supports.

```bash
npx skills add infinode/rig
```

You'll need Rig running and the `rig` CLI on your `PATH` (`rig install`).

More: https://rig.infinode.tech/docs/ai-skill

---

## Licensing

Rig is **free for up to four projects running at once** (discovery is
unlimited). A license lifts the cap. Activation is verified once, then trusted
**offline** on every launch — no recurring phone-home.

- Buy / manage a license: https://rig.infinode.tech/account
- How it works: https://rig.infinode.tech/docs (Licensing)

---

## Documentation

| Topic | Link |
|---|---|
| Install & setup | https://rig.infinode.tech/docs/setup |
| Projects & discovery | https://rig.infinode.tech/docs/projects |
| Frameworks & detection | https://rig.infinode.tech/docs/frameworks |
| `.rig` domains & DNS | https://rig.infinode.tech/docs/dns |
| CLI reference | https://rig.infinode.tech/docs/cli |
| AI skill | https://rig.infinode.tech/docs/ai-skill |
| Doctor & troubleshooting | https://rig.infinode.tech/docs/troubleshooting |

---

## Support

Found a bug or have a request? [Open an
issue](https://github.com/infinode-tech/rig-pub/issues). The Rig source lives in
a separate private repo; this repo is for **downloads and issues**.
