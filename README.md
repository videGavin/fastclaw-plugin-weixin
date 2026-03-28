# fastclaw-plugin-weixin

WeChat channel plugin for [FastClaw](https://github.com/fastclaw-ai/fastclaw) via the ilink bot API.

Bridges personal WeChat messages to FastClaw agents using long-poll, enabling AI-powered conversations through WeChat.

## Features

- **Long-poll message reception** via ilink bot API (`getupdates`)
- **Multi-account support** with automatic account discovery
- **Image sending** with CDN upload and AES-128-ECB encryption
- **Context token management** for proper reply threading
- **Sync buffer persistence** to avoid duplicate messages across restarts
- **Session expiry handling** with automatic backoff and retry
- **Markdown stripping** for clean WeChat message delivery
- **Voice message transcription** support
- **Quote/reply message** extraction

## Requirements

- Node.js >= 18.0.0
- FastClaw gateway
- WeChat ilink bot token (obtained via ilink bot registration)

## Installation

### From GitHub

```bash
fastclaw plugins install github.com/videGavin/fastclaw-plugin-weixin
```

### Manual

```bash
git clone https://github.com/videGavin/fastclaw-plugin-weixin.git
cp -r fastclaw-plugin-weixin ~/.fastclaw/plugins/weixin
```

## Account Setup

1. Create the accounts directory:

```bash
mkdir -p ~/.fastclaw/weixin/accounts
```

2. Create an `accounts.json` file listing your bot IDs:

```json
["bot-id-1", "bot-id-2"]
```

3. For each bot, create `~/.fastclaw/weixin/accounts/<bot-id>.json`:

```json
{
  "token": "your-ilink-bot-token",
  "baseUrl": "https://ilinkai.weixin.qq.com",
  "userId": "bot-user-id"
}
```

## Configuration

In your `fastclaw.json`:

```json
{
  "plugins": {
    "enabled": true,
    "entries": {
      "weixin": {
        "enabled": true
      }
    }
  }
}
```

### Plugin config options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `baseUrl` | string | `https://ilinkai.weixin.qq.com` | ilink API base URL |
| `accountsDir` | string | `~/.fastclaw/weixin/accounts/` | Directory containing account JSON files |

## Protocol

This plugin communicates with FastClaw via JSON-RPC 2.0 over stdin/stdout:

| Direction | Method | Description |
|-----------|--------|-------------|
| FastClaw → Plugin | `initialize` | Start plugin with config |
| FastClaw → Plugin | `channel.send` | Send message to WeChat user |
| FastClaw → Plugin | `shutdown` | Graceful shutdown |
| Plugin → FastClaw | `message.inbound` | Incoming WeChat message |

## Data Storage

```
~/.fastclaw/weixin/
├── accounts.json              # Bot ID list
├── accounts/
│   └── <bot-id>.json          # Per-bot credentials
└── data/
    ├── <bot-id>.sync-buf      # Long-poll cursor
    └── <bot-id>.context-tokens.json  # Reply context tokens
```

## License

MIT
