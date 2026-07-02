# frpsend

Expose local services to the internet via [FRP](https://github.com/fatedier/frp) tunnel.

Two modes:
- **frpsend** — share a directory as a downloadable file server
- **frpsend-ls** — relay [LocalSend](https://localsend.org) transfers through FRP

## Requirements

| Tool | Required | Purpose |
|------|----------|---------|
| [frpc](https://github.com/fatedier/frp) | Yes | FRP client (0.62.1+) |
| [miniserve](https://github.com/svenstaro/miniserve) | `frpsend` only | HTTP file server |
| [LocalSend](https://localsend.org) | `frpsend-ls` only | P2P file transfer |
| [gum](https://github.com/charmbracelet/gum) | No | Styled terminal output |

## Setup

```bash
cp frpc.toml.example frpc.toml
# Edit frpc.toml — set your server address and auth token
```

> **Note:** `frpc.toml` is git-ignored to prevent leaking credentials.

## Usage

### frpsend — File server

```bash
./frpsend              # Share current directory
./frpsend ~/Documents  # Share a specific directory
```

Open the displayed URL in a browser to download files.

### frpsend-ls — LocalSend relay

```bash
./frpsend-ls              # Start FRP + LocalSend
./frpsend-ls ~/file.pdf   # Open file location + LocalSend
```

Press `Ctrl+C` to stop all services.

## Installation

Clone the repo and make the scripts executable:

```bash
git clone https://github.com/YOUR_USERNAME/frpsend.git
cd frpsend
chmod +x frpsend frpsend-ls
```

Optionally add to your `PATH`:

```bash
export PATH="$PATH:/path/to/frpsend"
```

## License

[MIT](LICENSE)
