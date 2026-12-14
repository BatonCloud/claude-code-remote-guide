# Claude Code & Codex remotely: 5 ways to keep them running and check in from your phone

**English** · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

You started a long task in Claude Code (or Codex), and now you need to leave your desk. This guide compares the five practical ways to keep the agent working and check on it from your phone or another computer, with the exact commands for each.

Everything here is taken from the official docs linked under each section, checked in December 2026. Features change; if something is out of date, please open an issue.

> **Disclosure:** this guide is maintained by [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=en), which is option 5 below. Options 1–4 don't involve us, and we've tried to describe every option evenly. Corrections are welcome.

## At a glance

| | Keeps running with your laptop closed | Works with Codex | Own API key | What you need |
|---|---|---|---|---|
| 1. Remote Control | No (your computer must stay on) | No | No | Paid Claude plan |
| 2. Cloud sessions (Claude Code on the web) | Yes | No | No | Paid Claude plan |
| 3. Your own computer + SSH + tmux | No (your computer must stay on) | Yes | Yes | Port forwarding or a VPN to reach it from outside |
| 4. A VPS + SSH + tmux | Yes | Yes | Yes | A server you set up and maintain |
| 5. A hosted agent server (e.g. BatonCloud) | Yes | Yes | Yes | A subscription |

**Quick pick:**
- You have a Claude plan and your computer stays on → **1. Remote Control**.
- You have a Claude plan and want to close the laptop → **2. Cloud sessions**.
- You use Codex, an API key, or other terminal tools → **3**, **4** or **5**, depending on whether your computer stays on and whether you want to run a server yourself.

---

## 1. Remote Control (built into Claude Code)

Remote Control connects the Claude app on your phone (iOS / Android) or [claude.ai/code](https://claude.ai/code) in a browser to a Claude Code session **running on your own computer**.

Start it in any of these ways:

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

or type `/remote-control` (alias `/rc`) inside a running session.

Good to know:
- Available on Pro, Max, Ultra, Team and Enterprise plans. **API keys are not supported.** On Team and Enterprise, an organization Owner has to turn it on first.
- Your computer has to stay on and the `claude` process has to keep running. If your laptop sleeps or the network drops, Claude Code reconnects automatically when the machine comes back online.

Source: [Remote Control docs](https://code.claude.com/docs/en/remote-control)

## 2. Cloud sessions (Claude Code on the web)

A cloud session is a Claude Code session that runs on cloud infrastructure (by default, managed by Anthropic). It keeps running after you close your laptop, and you can check on it or steer it from any device.

Where to open it:
- Browser: [claude.ai/code](https://claude.ai/code)
- Phone: the **Code** tab in the Claude app (iOS / Android)
- The Claude desktop app
- Terminal:

```bash
claude --cloud
```

Good to know:
- Available on Pro, Max, Ultra and Team, and for Enterprise users whose seat includes Claude Code.
- The environment is managed by Anthropic, and it's for Claude Code only.

Sources: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Overview](https://code.claude.com/docs/en/overview)

## 3. Your own computer + SSH + tmux

Run the agent inside tmux on your own computer, then SSH in from your phone (any SSH app) and reattach.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

Good to know:
- Works with any terminal tool (Claude Code, Codex, others) and with your own API key.
- Your computer has to stay on. To reach it from outside your home or office network you need port forwarding or a VPN, and you're responsible for keeping SSH secure.
- Without tmux (or a similar tool), the agent session ends when the SSH connection drops.

Source: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. A VPS + SSH + tmux

Same as option 3, but on a rented Linux server, so your own computer can be off.

Install the tools on the server:

```bash
# Claude Code (native installer)
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor

# Codex CLI
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# or: npm install -g @openai/codex

# Codex with an API key
printenv OPENAI_API_KEY | codex login --with-api-key
```

Then use the tmux commands from option 3.

Good to know:
- Keeps running when your laptop is closed; works with Codex and your own API keys.
- You set up and maintain the server yourself: OS and security updates, SSH hardening, firewall, backups.

Sources: [Claude Code setup](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Codex sign-in with an API key](https://developers.openai.com/codex/auth)

## 5. A hosted agent server (e.g. BatonCloud)

A hosted service gives you a ready-made cloud server for coding agents, so you skip the server setup in option 4.

What [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=en) offers, stated plainly:
- Your own isolated server (microVM) with Claude Code preinstalled; you can install Codex and other tools on the same server.
- A browser terminal (Standard plan and up) that also works in a phone browser; apps are coming soon.
- You can use your own Anthropic API key on any plan.
- Paid servers keep running after you close the page.
- Plans start at $14.9/month (Lite: chat, files and API, **no terminal**). Running Claude Code in the terminal needs Standard ($39/month) or higher.

It's a paid service run by a third party, not by Anthropic or OpenAI.

---

## tmux cheat sheet

| Action | Command |
|---|---|
| New named session | `tmux new -s <name>` |
| Detach (leave it running) | `Ctrl+b`, then `d` |
| Reattach | `tmux attach -t <name>` |

## FAQ

**Can I use an Anthropic API key with Remote Control or cloud sessions?**
No. Both need a paid Claude plan. Options 3–5 work with your own API key.

**Which options work with Codex?**
Options 3, 4 and 5. Codex CLI runs in any terminal; options 1 and 2 are Claude Code features.

**Can I check on cloud sessions from a phone browser?**
The official docs list desktop browsers and the Claude app for iOS and Android. On a phone, use the Claude app.

## Contributing

Found something outdated or wrong? Open an issue or a pull request, ideally with a link to the official source.

## License

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude and Claude Code are trademarks of Anthropic; Codex is a trademark of OpenAI. This guide is not affiliated with or endorsed by either company.
