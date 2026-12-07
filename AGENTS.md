# AGENTS.md — influx-crypto-trader

## Where it lives now, and how to work here

### The canonical remote is the homelab Gitea

- **Canonical remote**: `http://100.109.222.14:3005/jordan/influx-crypto-trader.git` — the self-hosted Gitea instance running on the `homelab-dell` node. It is **private** and reachable **over the tailnet only** (Tailscale). The web UI is at `http://100.109.222.14:3005/jordan/influx-crypto-trader`.
- **GitHub is the historical origin, no longer the source of truth**: `github.com/jordanlanch/influx-crypto-trader` is the original copy everything came from. The migration was a **copy**: nothing was deleted, archived or disabled on GitHub.
- **The migration was a mirror** (`git clone --mirror` + `git push --mirror`): the history, the branches and the tags are identical to the ones on GitHub. Anything written from now on is new history, on top of that shared history.
