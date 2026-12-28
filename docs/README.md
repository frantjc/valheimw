# valheimw docs

Valheimw is a wrapper for the Valheim Dedicated Server. It installs the server with steamcmd, installs [Thunderstore](https://thunderstore.io/c/valheim/) mods and [BepInEx](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) alongside it, runs it, and serves information about its world over HTTP.

- [Install](#install): Docker, Go or a release binary.
- [Run](#run): the server, its password and its mods.
- [HTTP endpoints](#http-endpoints): the world, its seed and its mods.
- [Flags](#flags): every flag of `valheimw`.

## Install

With Docker, pull valheimw's image. It's tagged with each release's version, its major.minor and its major, such as `1.2.3`, `1.2` and `1`, and `latest`:

```sh
docker pull ghcr.io/frantjc/valheimw:3.5.9
```

With Go:

```sh
go install github.com/frantjc/valheimw/cmd/valheimw@latest
```

Or download a binary for linux/amd64 from the [latest GitHub release](https://github.com/frantjc/valheimw/releases/latest). Valheim's dedicated server needs the 32-bit libraries that steamcmd uses, such as `lib32gcc-s1` on Debian, which the image has.

Check that it works:

```sh
valheimw --version
```

## Run

Valheimw reads the server's password from the `VALHEIM_PASSWORD` environment variable. Valheim's server listens on UDP ports 2456 and 2457 by default, and valheimw's HTTP server on 8080:

```sh
docker run \
  -e VALHEIM_PASSWORD \
  -p 2456-2457:2456-2457/udp \
  -p 8080:8080 \
  ghcr.io/frantjc/valheimw:3.5.9 \
  --name=example \
  --world=example
```

Add mods by their Thunderstore name, case-sensitive, with `--mod`, which is repeatable. Valheimw installs the BepInEx version that the mods depend on, or the latest one if none do:

```sh
valheimw --mod=Advize/PlantEasily --mod=shudnal/ExtraSlots
```

## HTTP endpoints

| Path | Description | Turned off by |
| --- | --- | --- |
| `/healthz`, `/livez`, `/readyz` | Health checks. | |
| `/world.db`, `/<world>.db` | The world's `.db` file. | `--no-db` |
| `/world.fwl`, `/<world>.fwl` | The world's `.fwl` file. | `--no-fwl` |
| `/seed`, `/seed.txt`, `/seed.json` | The world's seed. `/seed` responds with JSON if asked to with the `Accept` header. | `--no-fwl` |
| `/map` | Redirects to the world's map on [valheim-map.world](https://valheim-map.world). | `--no-fwl` |
| `/worlds`, `/worlds.tar`, `/worlds.tgz`, `/worlds.tar.gz` | An archive of the `worlds_local` directory, also at `/worlds_local*`. `/worlds` responds with the archive that the `Accept` and `Accept-Encoding` headers ask for. | `--no-db` or `--no-fwl` |
| `/mods`, `/mods.tar`, `/mods.tgz`, `/mods.tar.gz` | An archive of the mods' plugins. Only when `--mod` is given. | |

## Flags

These are the flags of `valheimw` in its image, and so their defaults are those of the image.

```
Usage:
  valheimw [flags]

Flags:
      --addr int                           Port for valheimw to listen on (default 8080)
      --admin int64Slice                   Valheim server admin Steam IDs (default [])
      --backup-long duration               Valheim server -backuplong duration
      --backup-short duration              Valheim server -backupshort duration
      --backups int                        Valheim server -backup amount
      --ban int64Slice                     Valheim server banned Steam IDs (default [])
      --beta string                        Steam beta branch
      --beta-password string               Steam beta password
      --combat-modifier                    Valheim server -modifier combat
      --crossplay                          Valheim server enable -crossplay
      --death-penalty-modifier             Valheim server -modifier deathpenalty
  -d, --debug                              Print debug logs
  -h, --help                               Help for valheimw
      --instance-id string                 Valheim server -instanceid
  -m, --mod stringArray                    Thunderstore mods (case-sensitive)
      --name string                        Valheim server -name (default "valheimw")
      --no-build-cost                      Valheim server -setkey nobuildcost
      --no-db                              Do not expose the world .db file for download
      --no-fwl                             Do not expose the world .fwl file information
      --no-map                             Valheim server -setkey nomap
      --no-valheim                         Do not run Valheim
      --passive-mobs                       Valheim server -setkey passivemobs
      --permit int64Slice                  Valheim server permitted Steam IDs (default [])
      --player-events                      Valheim server -setkey playerevents
      --port int                           Valheim server -port (0 to use default)
      --portal-modifier                    Valheim server -modifier portals
      --preset                             Valheim server -preset
      --public                             Valheim server make -public
  -q, --quiet                              Minimize logs
      --raid-modifier                      Valheim server -modifier raids
      --resource-modifier                  Valheim server -modifier resources
      --save-interval duration             Valheim server -saveinterval duration
      --savedir string                     Valheim server -savedir (default "/home/valheimw/.cache/valheimw/valheim")
      --valheim-map-world-version string   Version of valheim-map.world to redirect to (default "0.221.4")
  -v, --verbose count                      More vebose logging
      --version                            Version for valheimw
      --world string                       Valheim server -world (default "valheimw")
```
