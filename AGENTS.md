# AGENTS.md — influx-crypto-trader

## Where it lives now, and how to work here

### The canonical remote is the homelab Gitea

- **Official repo**: `http://100.109.222.14:3005/jordan/influx-crypto-trader.git` — the self-hosted Gitea instance running on the `homelab-dell` node. It is **private** and reachable **over the tailnet only** (Tailscale). The web UI is at `http://100.109.222.14:3005/jordan/influx-crypto-trader`. **All work lives here**: branches, PRs, issues and pushes.
- **GitHub is the historical origin and is no longer used**: `github.com/jordanlanch/influx-crypto-trader` is the original copy everything came from. The migration was a **copy**: nothing was deleted, archived or disabled on GitHub, but **nothing is pushed to it any more** and it may be out of date.
- **The migration was a mirror** (`git clone --mirror` + `git push --mirror`): the history, the branches and the tags are identical to the ones on GitHub. Anything written from now on is new history, on top of that shared history.

### Agent access to the Gitea (push and API)

- **Where the Gitea API credential lives**: it is an agent token that lives **only on the node**, at `~/lab/gitea/agents-token.txt` (`600`), and it is fetched over SSH **at the moment it is used**. It is never copied to a file, a log, a command line or a commit, and it is never printed.
  - **`git push` / `git fetch`** against `http://100.109.222.14:3005` (the remote is called `origin` or `gitea`): an **inline** credential helper, with no temporary file, that answers only for that host and asks the node for the token:
  ```bash
  git -c credential.helper='!f() { [ "$1" = get ] || exit 0; host=; while IFS= read -r l; do case "$l" in host=*) host=${l#host=} ;; esac; done; [ "$host" = 100.109.222.14:3005 ] || exit 0; echo username=jordan; echo "password=$(ssh -o BatchMode=yes -o LogLevel=ERROR homelab cat lab/gitea/agents-token.txt)"; }; f' push origin <branch>
  ```
  - **REST API**: the `Authorization` header goes through curl's `--config`, on stdin, never in `argv`: `printf 'header = "Authorization: token %s"\n' "$(ssh homelab cat lab/gitea/agents-token.txt)" | curl --config - http://100.109.222.14:3005/api/v1/user`
  - **Scope of that token**: `read:repository, write:repository, read:issue, write:issue, read:user`. It cannot create repositories (`POST /user/repos` answers 403), it does not administer the account and it does not read the repositories' Actions secrets. If a push or a call answers 403, the token lacks that scope: tell the operator instead of forcing it.
  - **The node has to be reachable** (`ssh homelab`): the token does not exist outside the node and there is no way to authenticate without it.
