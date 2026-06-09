# gstack fork: no ngrok

This is a public fork of [garrytan/gstack](https://github.com/garrytan/gstack) with **ngrok removed**.

## What changed

- Removed the `@ngrok/ngrok` npm dependency
- Disabled automatic remote browser tunneling (`/tunnel/start`, `BROWSE_TUNNEL=1`)
- Local browser automation, QA, pair-agent on localhost, and all other gstack skills work unchanged

## Remote pair-agent

Remote multi-agent browser pairing no longer auto-starts an ngrok tunnel. Options:

- **Same machine:** use `/pair-agent` as before (localhost)
- **Different machine:** expose the browse daemon port with **Tailscale**, **SSH port forwarding**, or your org's approved tunnel

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/<your-org>/gstack-no-ngrok/main/setup | bash -s -- --global
```

Or clone and run `./setup` from this repo.

## Upstream

Track [garrytan/gstack](https://github.com/garrytan/gstack) for new features. This fork intentionally stays close to upstream except for ngrok removal.
