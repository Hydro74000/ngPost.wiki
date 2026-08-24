<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# Configuration

Languages: English | [Français](Configuration-fr)

This page gathers the practical configuration details that used to be scattered between the CLI page, examples, and release notes.

## Where ngPost stores configuration

Since **v5.4.0**, ngPost uses a per-user application configuration directory:

| Platform | Default config file |
|----------|---------------------|
| Linux    | `$XDG_CONFIG_HOME/ngPost/ngPost.conf` or `~/.config/ngPost/ngPost.conf` |
| Windows  | `%LOCALAPPDATA%\ngPost\ngPost.conf` |
| macOS    | `~/Library/Application Support/ngPost/ngPost.conf` |

You can still use a specific file for one run:

```bash
ngPost -c /path/to/ngPost.conf
```

## Migration from legacy paths (v5.4)

Older versions used different locations:

| Platform | Legacy path |
|----------|-------------|
| Linux/macOS | `~/.ngPost` |
| Windows | `ngPost.conf` next to the executable |

On first launch, if a legacy config exists and the new config file does not, ngPost copies the legacy file to the new location and keeps the original file in place. This lets v5.4+ use the new layout without breaking older installs.

## Stable folder name and adoption (from version 5.5)

Before version 5.5, the last directory segment could still be derived from the
program file name. Renaming an executable or installing/updating a renamed AppImage
could therefore create a second configuration folder and make settings or
history appear to have disappeared. From version 5.5, the segment is always
exactly `ngPost`, using the paths in the table above.

On the first normal start, when the canonical folder has no configuration or
history, ngPost can adopt one older name-derived folder:

- `ngPost.conf`, GUI settings, post-info models and persistent VPN profiles are
  copied atomically, without overwriting existing files;
- symbolic links, special files, backups and temporary VPN secrets are left
  untouched;
- the SQLite database and its WAL/SHM files are **never copied or moved**. An
  existing `POST_DB` is preserved; if an old default database exists but the
  config had no usable `POST_DB`, the adopted config points back to that exact
  old database;
- the old configuration remains usable with `-c`. When that folder is
  writable, a snapshot is written as `ngPost.conf.save`, or a timestamped
  `.save` variant when necessary;
- if several old folders exist, one is selected and the others are reported
  and left untouched.

A completed adoption or recorded decision writes
`.ngPost_config_migration`, making the decision one-shot. A failed adoption
does not start ngPost on a new empty history: it stops safely and retries on a
later launch. `--help`, `--version` and invalid syntax do not create or migrate
the folder. Supplying `-c` bypasses this automatic adoption; relative models
and VPN profiles continue to resolve from the explicitly selected config
folder.

## Related files in the config directory

The same directory is also used for per-user ngPost data:

- `ngPost.conf`: main configuration file.
- `ngPost_history.sqlite`: default structured SQLite post history database.
- `vpn/`: imported OpenVPN/WireGuard profile files.
- `vpn/runtime/`: short-lived VPN authentication files while a VPN connection is active.

## History database

`POST_HISTORY` was the old CSV history file. Since v5.4.0, the main history is a SQLite database.

```ini
POST_DB = /path/to/ngPost_history.sqlite
HISTORY_STORE_PASSWORDS = true
```

Use `POST_DB` to move the database somewhere else. Existing CSV history can be imported from the CLI:

```bash
ngPost --history_import_csv /path/to/POST_HISTORY.csv
```

See [History and resume](History-and-Resume) for the full workflow.

## Common configuration keys

| Key | Purpose |
|-----|---------|
| `nzbPath` | Default folder for generated NZB files. |
| `GROUPS` | Newsgroups used for posting. |
| `GROUP_POLICY` | How posts are distributed when several groups are configured. |
| `FROM` / `GEN_FROM` | Fixed or generated poster email. |
| `POST_DB` | Structured SQLite history database path. |
| `RAR_PATH`, `PAR2_PATH` | External tool paths when bundled tools are not used. |
| `VPN_AUTO_CONNECT` | Automatically start/stop the configured VPN profile when needed. |
| `POST_INFO_TEMPLATE` | Model used to write a post info file after each post. |

## Post info files

*From version 5.5 on.*

ngPost can write a small text file next to each NZB, describing the post: name,
size, archive name, plus your own title, portal link or category. Some Usenet
indexes ask for such a file.

It knows no index format: you provide the model, it fills in the blanks. The
feature is off until `POST_INFO_TEMPLATE` is set.

See [Post info files](Post-Info-Files) for the step by step guide.

For every CLI switch and automation option, see [Command line usage](Command-Line-Usage).

For the complete configuration-file reference, including all supported keys and examples, see [ngPost.conf reference](NgPost-conf).
