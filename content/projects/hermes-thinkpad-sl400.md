---
title: "running hermes agent on a thinkpad sl400"
tags: [meta, tech]
---

_Hermes Agent is an open-source autonomous AI agent built by Nous Research. It has a built-in learning loop, it creates skills from experience, persists knowledge across sessions, searches its own conversation history, and builds a model of who you are over time. It runs locally, connects to any LLM provider, and can be reached via Telegram or Discord while it works on your machine._

I set up Hermes Agent on my ThinkPad SL400. Here's what actually happened.

---

## why

I have this ThinkPad SL400. It's from 2009. Intel Core 2 Duo, 3GB RAM, 250GB HDD, 1280x800 LVDS panel. I've been running Arch Linux on it for quite some time now (repurposed my old arch dotfiles) because I enjoy configuring things manually with a granular control. It forces you to understand what's actually happening underneath. It's a deliberate choice to stay dumb in the good way.

When I wanted a proper AI agent setup, not just a chatbot but something with memory, skills, scheduled tasks, and multi-platform delivery, I didn't want to spin up a cloud VM and forget about it. I wanted it running locally, on this machine, because the whole point of having a personal agent is that it lives with you. So I put Hermes Agent on the SL400.

This post is about what that actually involved, what broke, and how I fixed it.

---

## the machine and OS

the SL400 runs Arch Linux with bspwm as the window manager. The terminal is URxvt. Display is 1280x800 on LVDS-1, handled by xrandr at native resolution. the initial DPI was set to 108 in `~/.Xresources` which made everything feel zoomed in, that was the first thing I fixed by setting it to 96 and reloading with `xrdb -merge ~/.Xresources`.

the config:

- OS: arch linux
- WM: bspwm
- Hotkey daemon: sxhkd
- Status bar: polybar
- Terminal: URxvt
- Shell: zsh with omz and p10k

![Desk setup with the SL400 and peripherals](assets/hermes-thinkpad-sl400-desk-setup.webp)

---

## installing hermes

hermes has a one-liner install:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

this installs uv, Python 3.11, Node.js, ripgrep, ffmpeg, and the Hermes CLI itself. On the SL400 it took about 10 minutes, which is fine as the machine is not in a hurry.

after install:

```bash
hermes
```

first run initializes the config at `~/.hermes/`. The directory structure:

```
~/.hermes/
├── SOUL.md         # agent persona
├── memories/
│   ├── MEMORY.md   # environment facts
│   └── USER.md     # user preferences
└── hermes-agent/   # clone of the repo
```

I kept the SOUL.md minimal and just the default template. The memories are where it gets interesting: these persist across sessions so the agent learns about the machine over time.

---

## terminal font setup (where things broke)

the first real problem was not Hermes, but rather it was the terminal.

hermes uses Powerlevel10k (p10k) for its prompt. P10k needs a Nerd Font to render the status icons. On my machine, the icons were partially working in fastfetch (my system info tool) but missing in the actual terminal prompt. The clock icon, some status glyphs, the activity indicators: all broken.

diagnosis:

```bash
echo $TERM
fc-match
fc-list | grep -i nerd
cat ~/.zshrc
cat ~/.Xresources
xrdb -query
```

what I found:

1. `TERM=rxvt-unicode-256color` running in URxvt
2. P10k was configured for Nerd Font v3
3. MesloLGM Nerd Font Mono was installed and covering most glyphs
4. Some icons were falling back to FreeSans, meaning Meslo didn't have every glyph Hermes uses
5. The system had a symbols-only Nerd Font pack under `~/.local/share/fonts/NerdFontsSymbolsOnly`
6. `ttf-noto-nerd` was also installed

the fix was to build a font stack in `~/.Xresources` and `~/.Xdefaults` so URxvt has fallbacks:

```
URxvt.font: xft:NotoSans Nerd Font:style=Regular:size=10,\
             xft:MesloLGM Nerd Font Mono:style=Regular:size=10,\
             xft:Symbols Nerd Font Mono:style=Regular:size=10
```

then:

```bash
fc-cache -f ~/.local/share/fonts/
xrdb -merge ~/.Xresources
```

after reloading, the icons rendered correctly. The key insight: Meslo was not broken, it just doesn't cover every glyph. adding NotoSans Nerd Font and the Symbols Nerd Font Mono as fallbacks completed the stack.

![Hermes agent running on the SL400 with stable icon rendering](assets/hermes-thinkpad-sl400-screenshot.webp)

---

## the hermes configuration

the config lives at `~/.hermes/config.yaml`. I set up my model provider and API key, then ran `hermes model` to select my preferred LLM. Since the SL400 is a light machine, I route the actual inference to a remote endpoint, the local side just handles orchestration, tool calls, and memory.

skills are stored in `~/.hermes/skills/` and loaded on demand. The agent can create new skills autonomously after complex tasks — this is the learning loop part. Over time, the skill directory grows with reusable workflows specific to how I work.

cron jobs run via the built-in scheduler. Daily reports, weekly audits, anything you can describe in natural language gets scheduled and delivered wherever you want (Telegram, Discord, etc.). I have a few cron jobs running to check system health on the SL400 and send alerts.

---

## what the memory system does

the `MEMORY.md` and `USER.md` files are the persistent layer. After a troubleshooting session, the agent can write what it learned to memory so it doesn't need to rediscover it next time.

current memory entries on the SL400:

- The Nerd Fonts symbols-only pack location
- The LVDS-1 1280x800 display configuration and the DPI fix
- The font stack composition
- User preference: no UI glyph changes without explicit request; prefer broadening fallback coverage

the agent checks these on startup and during conversation. This is the part that makes Hermes feel like it actually knows the machine and not just the current session, but the history of it.

---

## current state

the SL400 runs Hermes as a daily driver now. It's not fast, the agent response time is bounded by network latency to the model endpoint, but the local layer (memory, skills, cron, tool execution) runs entirely on-device. The gateway can be reached via Telegram when I'm away, which means I can check on the machine, run diagnostics, or trigger tasks from my phone.

---

## things i learned

**P10k icon rendering is a font stack problem, not a GPU problem.** I initially thought the LVDS panel or Intel GMA graphics were the culprit. They weren't.

**Meslo Nerd Font covers most glyphs but not all.** Hermes uses a few icons that resolve to FreeSans fallback, which means broken glyphs instead of the right symbols. The Symbols Nerd Font Mono fills the gap.

**Memory is the real feature.** The ability to persist environment facts, user preferences, and learned workflows across sessions is what separates a chat interface from an actual agent.

![ThinkPad SL400 closeup, the machine this whole post is about](assets/hermes-thinkpad-sl400-closeup.webp)

---

thank you dear viewer for reading this! it means more than you think.

