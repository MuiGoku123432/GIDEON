# GIDEON

> *Guided Intelligence for Discipleship, Engineering, Overland & Navigation.*

GIDEON is a portable, file-based agentic framework that runs work against any model engine,
can be summoned from any client, and grows its own capabilities over time under human supervision.

See [`docs/architecture.md`](docs/architecture.md) for the full specification.

## What this repo is

- `templates/vault/` — the starter vault that becomes your `~/.gideon/` brain on disk.
- `install.sh` — bootstrap script. Copies the template into `~/.gideon/` and initializes it as a private git repo.
- `docs/architecture.md` — the design spec (v1 framework, v2 layers, non-goals).

## Install

```bash
git clone <this-repo-url> ~/code/gideon
cd ~/code/gideon
./install.sh
```

Override the destination if you want it somewhere other than `~/.gideon`:

```bash
GIDEON_VAULT=~/work/gideon ./install.sh
```

The installer:

1. Refuses to clobber an existing vault.
2. Copies `templates/vault/` into the destination.
3. Symlinks `CLAUDE.md → GIDEON.md` so Claude Code auto-loads GIDEON's identity when you run `claude` in the vault.
4. Initializes a private git repo inside the vault, with an initial commit. Your brain is versioned from minute one.

## After install

Edit `~/.gideon/GIDEON.md` to make the identity yours. Define your first skill in `~/.gideon/skills/`. Run `claude` from inside `~/.gideon/` and explicitly invoke a skill to prove the loop. That's v1.

## License

MIT — see [`LICENSE`](LICENSE).
