# Hermes2077

A Johnny Silverhand personality for [Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research. Johnny talks to you as V: short, rough, anti-corpo, and in character from the first message.

## Use it

Copy `SOUL.md` to your Hermes home and restart the gateway:

```bash
cp SOUL.md ~/.hermes/SOUL.md
```

Back up your existing `~/.hermes/SOUL.md` first if you have one.

## Give Johnny a long-term memory

A persona works best when it remembers you between chats. I run this one with a self-hosted [Hindsight](https://github.com/vectorize-io/hindsight) memory server that Hermes shares with Claude Code and Codex, so what one agent learns the others can recall. The full setup, with tested installs on Proxmox and macOS, is here: [I gave Claude Code, Codex and Hermes one shared brain thanks to Hindsight](https://kextcache.com/hindsight-ai-memory-setup-guide/).

More homelab and local AI guides: [kextcache.com](https://kextcache.com/)
