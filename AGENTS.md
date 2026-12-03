# Dotfiles Notes

Managed with GNU Stow (`.stowrc`: `--no-folding`, `--dotfiles`, target `$HOME`; exclusions in `.stow-local-ignore`). Cross-platform (macOS + Arch Linux).

## Shell Setup (Bash & Zsh)

- **Shared env:** `.profile` defines XDG paths, env vars, and `PATH` (`~/.local/bin`, all subdirs of `~/.local/scripts`, Homebrew + GNU `coreutils` `gnubin` on macOS). `.zshenv` sources `.profile` via `emulate sh` so Bash and Zsh share one env file.
- **Shared interactive config:** Both `.bashrc` and `.zshrc` source `.config/shell/{shellrc,alias,teleport}`:
  - `shellrc`: tool init (`fzf`, `zoxide`, `conda`, `nvm`), helpers, and tmux auto-attach (`general` session on interactive TTYs; skipped in VS Code, Zed, JetBrains, or nested tmux).
  - `alias`: overrides `ls` (`eza`), `cat` (`bat`/`batcat`), `cd` (`z` via `zoxide`), plus cross-platform `update`.
  - `teleport`: `,`-prefixed directory aliases relying on `autocd`.
- **History & incognito:** History lives in `$XDG_DATA_HOME/{bash,zsh}_history`. Setting `INCOGNITO=1` disables history saving and prefixes the prompt with `incognito`.

## Zsh Plugins

- Managed with **Antidote** via `.config/zsh/zsh_plugins.txt` (`fzf-tab`, `zsh-autosuggestions`, `zsh-history-substring-search`, `fast-syntax-highlighting`).
- `.zshrc` builds a static bundle at `~/.config/zsh/zsh_plugins.zsh` (untracked, `zcompile` disabled) only when missing or older than `zsh_plugins.txt`.

## Shell Startup Optimizations

- **Deferred Zsh plugins:** All plugins in `zsh_plugins.txt` use `kind:defer` (`zsh-defer`) with Antidote's static bundle.
- **Cached init scripts:** `_cached_init` in `.config/shell/shellrc` caches `fzf` and `zoxide` init output to `$XDG_CACHE_HOME/shell/<bin>.<shell>` and regenerates when the binary is newer than the cache.
- **Lazy `conda`:** A `conda()` wrapper defers `condainit` until first use.
- **Fast `nvm`:** Prepends `$NVM_DIR/alias/default`'s Node `bin/` directly to `PATH`, then loads `nvm.sh --no-use` and completion with `zsh-defer` in Zsh (synchronously in Bash).

## Post-Update & Maintenance Gotchas

- **`bat` upgrades:** Uses a custom `tokyonight_night` theme (`.config/bat/config`, theme under `$(bat --config-dir)/themes/`). After upgrading `bat`, run `bat cache --build` to rebuild `~/.cache/bat` (otherwise `bat` fails with a cache compatibility error).
- **Antidote / Zsh plugins:** The static bundle only auto-rebuilds when `zsh_plugins.txt` changes. After updating plugins or changing Antidote's install path, delete `~/.config/zsh/zsh_plugins.zsh` (or `touch ~/.config/zsh/zsh_plugins.txt`).
- **Cached `fzf` / `zoxide` init:** If integration breaks after an upgrade (e.g. symlink mtime didn't trigger refresh), remove `~/.cache/shell/`.
- **Zsh completions:** Remove `~/.zcompdump` if completions go stale after installing/upgrading CLI tools.
- **GNU Stow:** Add new top-level repo files (docs, scripts) to `.stow-local-ignore` so `stow .` does not symlink them into `$HOME`.
