# AGENTS.md

Fornax is a personal Nix flake that installs a terminal dev environment: fish, tmux, NvChad, lazygit, lazysql, yazi, starship, zoxide, fastfetch, ffmpeg, cava, bitwarden-cli, btop, git/gh, plus the opencode CLI config bundle (opencode.json, AGENTS.md, skills). Install is via the `homeManagerModules.default` output — there is no `nix run` / `nix profile` path. Targets `x86_64-linux` and `aarch64-linux` only.

Global agent rules (commit style, branch safety, comments policy, language) live in `opencode/AGENTS.md` and are inherited automatically through `opencode/opencode.json` (`"instructions": ["./AGENTS.md"]`). Do not duplicate them here.

## Build & Run

- `nix flake show` — list outputs (`packages`, `homeManagerModules`, `devShells`).
- `nix develop` — dev shell with the formatters/linters from `toolingPackages` (stylua, alejandra, shfmt, black, isort, pyright, gopls, nixd, nodejs, prettier, …). Use this when editing the flake itself. The same set is also exposed inside the home-manager install — no hooks run them, invoke manually.
- End-user install: home-manager only. Add fornax to flake inputs, import `fornax.homeManagerModules.default`, set `programs.fornax.enable = true`. Full snippet in `README.md`.

## Layout

- `flake.nix` — outputs. `homeManagerModules.default` wires fish, tmux, NvChad, the opencode binary and configuration, the `xdg.configFile` symlinks, bun, the five activation hooks, and the `agent-skills-nix` Home Manager module. Also pins the flake inputs for the local and remote skills.
- `lib/default.nix` — pure config: `configPaths`, `extraPackages`, `toolingPackages`, `tmuxPlugins`, `nvchadConfig`, `secretsFile`.
- `fish/` — config files (`config.fish`, `aliases.fish`, `env.fish`, `ffmpeg.fish`, `conf.d/`). The secrets helpers (`restore-secrets`, `update-secrets`, `restore-backup-secrets`, `clean-secrets`, `shred-secrets`) and other functions are defined inline in `flake.nix` under `programs.fish.functions`. `fish_plugins` only declares `jorgebucaran/fisher` (the plugin manager; no plugins installed by fornax).
- `tmux/tmux.conf` + `tmux/minimal.conf` — concatenated at build time into `programs.tmux.extraConfig`.
- `nvim/nvchad-starter/` — vendored NvChad v2.5 starter, locally customized. Theme: `wallsync` (`lua/chadrc.lua`).
- `btop/btop.conf` — symlinked to `~/.config/btop/btop.conf` by `xdg.configFile`.
- `cliamp/config.toml` — NOT managed by `xdg.configFile`. cliamp rewrites `config.toml` in place to persist runtime state (shuffle toggle, etc.), which fails against a read-only store symlink. The `setupCliamp` activation hook copies it from the repo to `~/.config/cliamp/config.toml` (regular, writable file) on every switch instead.
- Starship config is declared via `programs.starship` in `flake.nix` (home-manager's `modules/programs/starship.nix`): `settings` is the Nix attrset serialized to `~/.config/starship.toml`, and `enableFishIntegration = true` injects `starship init fish | source` into `fish.interactiveShellInit` (replaces the manual line previously in `fish/config.fish`).
- `opencode/` — OpenCode CLI config bundle (host config, Slim preset, global rules, own `.gitignore`).
- `skills/` — local OpenCode skills, materialized to `~/.config/opencode/skills/` on every switch via `agent-skills-nix`. Current entries: `bubbletea-go-tui-builder`, `rust-gtk4-expert`. Remote skills come from the pinned `cloudflare-skills` flake input (`cloudflare/skills`; enabled: `cloudflare`, `wrangler`, `workers-best-practices`).
- Root `.gitignore` only ignores `result` / `result-*` (Nix build symlinks). Don't add generated Nix store paths to commits.

## Flake Inputs

- `nixpkgs` (`nixpkgs-unstable`) — package source.
- `llm-agents` (`github:numtide/llm-agents.nix`) — source of `packages.<system>.opencode` (prebuilt upstream binary, auto-bumped daily; `nixpkgs` follows ours).
- `nix4nvchad` (`github:nix-community/nix4nvchad`) — used internally to build `packages.<system>.nvchad`. Consumers do not need to declare it.
- `agent-skills` (`github:Kyure-A/agent-skills-nix`) — Home Manager module that discovers, selects and syncs skills into agent targets.
- `cloudflare-skills` (`github:cloudflare/skills`, non-flake) — source of the Cloudflare skills (subdir `skills`). Enabled via `programs.agent-skills.skills.enable`. Bump via `nix flake update cloudflare-skills`.
- `blender-mcp` (`git+https://projects.blender.org/lab/blender_mcp`, non-flake) — source for `packages.<system>.blender-mcp` (the Blender MCP server binary; built from the `mcp/` setuptools subdirectory with `python3Packages.buildPythonApplication`). Installed into `home.packages` and wired as the local `blender` MCP server in `opencode/opencode.json`. Bump via `nix flake update blender-mcp`.

## Flake Outputs

Three outputs, all system-conditional on `["x86_64-linux" "aarch64-linux"]`:

- `packages.<system>.nvchad` (default) — pre-built NvChad derivation (`nix4nvchad.packages.${system}.default` overridden with fornax's starter repo + `dontWrapQtApps`). Power users can install standalone, but the home-manager module is the recommended entrypoint.
- `homeManagerModules.default` — the normal entrypoint. Pulls `nvchad` from `self.packages.<pkgs.system>.nvchad`, so consumers do not need to declare `nix4nvchad`.
- `devShells.default` — exposes `termCfg.toolingPackages pkgs` via `pkgs.mkShell`.

## Activation Hooks

All five are `entryAfter ["linkGeneration"]` so they run after symlinks are in place:

- `refreshTmux` — non-destructive: if a tmux server is alive, updates `default-shell` + global `SHELL` to the new fish and re-sources `~/.config/tmux/tmux.conf`. Existing panes are left untouched.
- `syncOpencodeConfig` — overwrites `~/.config/opencode/{opencode.jsonc, oh-my-opencode-slim.jsonc, AGENTS.md, skills/}` from the fornax derivation on every switch. The repo is the source of truth; local edits there are wiped. Anything else under `~/.config/opencode/` is left alone.
- `setupNpm` — replaces `~/.npmrc` with one pinning `prefix` and `global-prefix` to `~/.cache/npm/global`. Required for `npm i -g` under Nix's read-only `nodejs`.
- `setupCliamp` — overwrites `~/.config/cliamp/config.toml` from the repo on every switch (`rm -f` first so a stale symlink is never written through; safe even with the cliamp daemon running since it only reads the config at startup). Because cliamp stores runtime state (shuffle, etc.) inside this file, a `home-manager switch` resets it to the repo value.
- `installNvChad` — destructive: if `~/.config/nvim` exists as a real directory, it is renamed to `~/.config/nvim_<timestamp>.bak`; then the NvChad config from the freshly built `nvchadPkg` is copied in. Don't rely on pre-existing nvim config surviving a `home-manager switch`.

## Adding a Tool / Function / Skill

**Tool** (CLI binary added to the home environment):
1. Add the nixpkgs package to `extraPackages` in `lib/default.nix` — wired into `home.packages` by `flake.nix`.
2. If it's dev tooling that should also be available inside nvim, add it to `toolingPackages` in `lib/default.nix`. `toolingPackages` is reused by `extraPackages` and `nvchadConfig.extraPackages`.

**Fish function** (defined inline in `flake.nix` under `programs.fish.functions`):
1. Add the function body as a Nix string in the `functions` attrset of `programs.fish` (`flake.nix`'s `homeManagerModules.default`). No `configPaths`/`xdg.configFile` registration is needed — home-manager writes them to `~/.config/fish/functions/` directly.

**Skill** for OpenCode:
1. Drop a directory under `skills/<name>/` with a `SKILL.md` (frontmatter `name` must match the directory name). It auto-flows into `~/.config/opencode/skills/` on every switch via `agent-skills-nix`.
2. Remote skills (currently `cloudflare-skills`) are pinned inside `flake.nix` as non-flake inputs and selected via `programs.agent-skills.skills.enable`. Bump the matching input `rev` in `flake.lock` when updating.

## Secrets Workflow

Fish functions defined inline in `flake.nix` (`programs.fish.functions`). Storage path: `~/.local/share/secrets/fish.fish` (chmod 600 after restore). All vault-touching commands start with `bw-auth`, a shared helper that inspects `bw status` (NOT `bw login --check`, which succeeds with a stale session): unauthenticated/failed status → `bw logout` + `bw login --raw`; locked → `bw unlock --raw` (falls back to fresh login if unlock fails); then a guarded `bw sync`. Callers check `if not bw-auth; return 1; end` and never continue past a failed `bw` step. Item lookups always go through `bw-item-id <name>` (exact-name filter over `bw list items --search`) and then `bw get item <id>` — never `bw get item <name>`, which does a substring search and matches `fish-secrets-backup` when asked for `fish-secrets`.

- `restore-secrets` — `bw login` if needed → `bw unlock --raw` (exported as `BW_SESSION`) → `bw sync` → `bw get notes fish-secrets`.
- `update-secrets` — uploads `~/.local/share/secrets/fish.fish` to the `fish-secrets` Bitwarden item. Single confirmation before any vault write. Order: write the current vault value to `fish-secrets-backup` (create or update, jq-based `bw create item`/`bw edit item <id>` — note: `bw update` is the self-update command in bw CLI ≥ 2025) → update `fish-secrets` → verify via `bw sync` + re-fetch + `cmp`. If `fish-secrets` doesn't exist in the vault, it skips the backup and creates the item. Temp files holding secrets are `shred -u`'d. Requires `jq` (in `extraPackages`).
- `restore-backup-secrets` — recovery path for a bad `update-secrets` upload: downloads `fish-secrets-backup` to `~/.local/share/secrets/fish.fish` (no vault writes). Fails if the backup item doesn't exist. Shows a diff between the previous local file and the restored backup when they differ. Fix the local file afterwards and re-run `update-secrets`.
- `clean-secrets` — `rm` + `rmdir`.
- `shred-secrets` — `shred -u -v -z -n 3` + `rmdir`.

All five are fish functions written by home-manager and callable from any fish shell.

## Neovim

NvChad v2.5 (`nvim/nvchad-starter/init.lua` pins `branch = "v2.5"`). Format Lua with stylua per `nvim/nvchad-starter/.stylua.toml`: column 120, 2-space indent, `Unix` line endings, double quotes preferred, `call_parentheses = "None"`. Theme: `wallsync` (set in `lua/chadrc.lua`); the generated theme file is written by the WallSync plugin to `~/.local/share/nvim/lazy/base46/lua/base46/themes/wallsync.lua`.

> Don't edit `fish/conf.d/fish_frozen_theme.fish`. It is auto-generated by fish 4.3's `fish_config` migration and will be overwritten. To override theme variables, delete it and add `set --global fish_color_*` lines to `config.fish` instead (see the header comment in the file).

## tmux

- Prefix is `C-Space`, not the default `C-b` (`tmux/tmux.conf`).
- `vim-tmux-navigator` (C-hjkl) is loaded conditionally on both `$TMUX_PLUGIN_DIR/share/tmux-plugins/...` (nixpkgs layout) and `~/.tmux/plugins/...` (Home Manager flat layout). Do not collapse those two `if-shell` checks; commit `1068e9b` was a fix for this exact path.
- Plugins via `tmuxPlugins` in `lib/default.nix`: `sensible`, `yank`, `vim-tmux-navigator`.
- `allow-passthrough on` is required for yazi.

## OpenCode Sub-bundle

`opencode/opencode.jsonc` enables remote MCP servers `context7`, `deepwiki`, `gitmcp`, `excalidraw`, the five Cloudflare ones (`cloudflare`, `cloudflare-docs`, `cloudflare-bindings`, `cloudflare-builds`, `cloudflare-observability` — first use of the account-scoped ones triggers OAuth via `opencode mcp auth cloudflare`), plus local `nixos` (backed by `mcp-nixos` from nixpkgs) and `blender` (backed by `packages.<system>.blender-mcp`, built from the `blender-mcp` flake input). It also loads the browser annotation plugin and `oh-my-opencode-slim@latest`. `permission: "allow"` (all tool calls auto-approved — be careful), `lsp: true`, `instructions: ["./AGENTS.md"]` (loads the global rules file into every OpenCode session).

`opencode/oh-my-opencode-slim.jsonc` selects Slim's OpenAI preset using the available `openai/gpt-6.2-sol` and `openai/gpt-6-luna` models. Slim requires OpenCode 2.4.3 or newer. `flake.nix` pins the `opencode2` package to 2.4.6 using the official platform tarballs and their hashes.

Materialization:
- The derivation `${opencodeXdg}/opencode/` (built inside `homeManagerModules.default`) combines `opencode/opencode.jsonc`, `opencode/oh-my-opencode-slim.jsonc` and `opencode/AGENTS.md`.
- The `agent-skills` Home Manager module materializes skills from the bundle into `~/.config/opencode/skills/` via its own activation hook (`agent-skills`), which runs after `writeBoundary` and `--delete`s via rsync on every switch.
- The `syncOpencodeConfig` hook overwrites `~/.config/opencode/{opencode.jsonc, oh-my-opencode-slim.jsonc, AGENTS.md}` from that derivation on every switch. The skills directory is left to `agent-skills` and other `~/.config/opencode/` content is untouched.
- The `opencode` binary is installed at `~/.nix-profile/bin/opencode` via `home.packages` from `packages.<system>.opencode2` of the `llm-agents` flake input, with the version and source overridden in `flake.nix` to meet Slim's host requirement. The package retains its Nix runtime wrappers for `ripgrep`, `libstdc++`, Wayland and XCB. OpenCode auto-discovers `~/.config/opencode/opencode.jsonc` via `$XDG_CONFIG_HOME`. The local `mcp-nixos` MCP server is reached because `mcp-nixos` is in `extraPackages` (already on PATH for the binary to spawn).

- To bump: `nix flake update llm-agents` (its bot tracks upstream releases daily).
## Verify After Edits

There is no CI, no test suite, and no pre-commit hook. The only correctness loop is Nix evaluation:

- `nix flake check --no-build` — type/eval check across all outputs (preferred; cheap).
- `home-manager build` in a consumer config that imports this module — the real instantiation test.
- After Lua edits, run `stylua --check <changed>` (config at `nvim/nvchad-starter/.stylua.toml`).
- After fish/tmux config edits, do a `home-manager switch` and visually smoke-test (the `refreshTmux` hook will keep your panes alive).

## Bumping the Pinned Bun

Bun is pinned in `flake.nix` via `fetchurl` against the official GitHub release zip. To bump:

1. Change `bunVersion` in `flake.nix`.
2. Regenerate both `sha256`:
   ```
   nix-prefetch-url --type sha256 https://github.com/oven-sh/bun/releases/download/bun-v${VER}/bun-linux-x64.zip
   nix-prefetch-url --type sha256 https://github.com/oven-sh/bun/releases/download/bun-v${VER}/bun-linux-aarch64.zip
   ```

## Updating the Consumer Lock

The `installNvChad` hook copies `${nvchadPkg}/config/.` from a freshly built `nvchadPkg` derivation. That derivation's content is determined by `self + "/nvim/nvchad-starter"` and therefore by the **git HEAD of this repo at build time** in the consumer flake.

If the consumer pins fornax via `flake.lock` (typical: `github:Axenide/Fornax`), pushing a new commit here is **not** enough — the consumer's lock still points at the previous revision, so `home-manager switch` will keep building from the old `nvchad-starter` (and silently reuse the cached store path). After pushing a commit to this repo, in the consumer config:

```
nix flake update fornax    # bumps the rev in flake.lock
home-manager switch        # rebuilds nvchadPkg with the new starter
```

Symptom of skipping this: `~/.config/nvim/` after `home-manager switch` looks like the previous switch's content even though you just changed files in this repo.

## Known Non-portable Bits

User-specific paths that will fail on a fresh machine. Do not "fix" them for portability unless asked.

- `fish/config.fish` — `conda-on` hardcodes `/home/adriano/.local/share/miniforge3/bin/conda`.
- `fish/aliases.fish` — `anifetch` references `~/.adrien.gif`.
- `fish/config.fish` — assumes `~/.cache/.bun/bin`, `~/.bun/bin`, and `~/.local/share/go/bin` exist on PATH.
