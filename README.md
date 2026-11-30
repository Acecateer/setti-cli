# setti

The command-line tool for [Setti](https://setti.gg). `setti pull` writes your game's published Setti configurations into its local copy: the Luau module your servers start on until Setti answers.

## Install

With [Rokit](https://github.com/rojo-rbx/rokit):

```bash
rokit add Acecateer/setti-cli setti
```

Builds are published for Windows (x86_64), macOS (x86_64, aarch64) and Linux (x86_64, aarch64).

## Set up

Add `setti.toml` at your game's repo root:

```toml
url = "https://setti.gg"                    # optional, this is the default
output = "src/Server/SettiLocalCopy.luau"   # where the local copy goes
key_env = "SETTI_KEY"                       # optional: the variable holding the key
env_file = ".env"                           # optional: read when that variable isn't set
```

Make a game API key that allows local copy pulls on your game's setup page in Setti, and put it in `.env` (keep that file out of git):

```bash
SETTI_KEY=setti_gk_...
```

## Use

```bash
setti pull
```

Writes both environments' latest published versions into `output` (making its folder), plus which environment each linked universe belongs to, so a live server starts on the right copy. Pass it to `Setti:Start` as `LocalCopy`, and keep it where players can't see it: it holds private keys.

| Flag | |
|---|---|
| `-c, --config <path>` | Settings file (default `setti.toml`; its paths are relative to it) |
| `-u, --url <url>` | Setti console address |
| `-o, --output <path>` | Where the local copy goes |
| `--key-env <name>` | Environment variable holding the key |
| `--strict` | Fail without writing anything when Setti can't be pulled |

Flags override `setti.toml`. An environment your key doesn't cover keeps its earlier copy.

Run `setti pull` from your serve and build scripts. When Setti can't be pulled (no key, offline, a refused key), a plain pull keeps the existing copy, or writes an empty one so the game still builds, and only warns. Release builds should run `setti pull --strict`, which exits with an error instead, so a release never ships without a fresh copy.
