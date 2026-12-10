# AGENTS.md

Guidance for AI coding agents working on buffon.nvim. Human contributors should read [CONTRIBUTING.md](./CONTRIBUTING.md), which this file summarises and extends.

## Project

Buffon is a Neovim plugin, written in Lua, that shows a window with the list of open buffers, organised in pages, with shortcuts to jump to, move and close them.

- Entry point: `lua/buffon/init.lua` (`setup()` reads the config and instantiates the objects).
- Orchestration: `lua/buffon/maincontroller.lua` maps keybindings (`get_shortcuts`) and Neovim autocommands (`get_events`) to actions, then refreshes the main window.
- The rest of the modules are listed in the "Project Structure" section of CONTRIBUTING.md.
- The code is object oriented: each file defines a class with `new()` and methods using `:`. Follow the same style and add LuaCATS annotations (`---@class`, `---@param`, `---@return`).

## Commands

| Task | Command | Notes |
| --- | --- | --- |
| Tests | `make test` | Needs `packages/plenary.nvim` and `packages/nvim-web-devicons` (see below). Uses plenary's busted runner. |
| Lint | `make lint` | Runs `luacheck lua/ --globals vim`. Must report 0 warnings / 0 errors. Install with `brew install luacheck` or `luarocks install luacheck`. |
| Format | `make fmt` | Runs `stylua`. See the indentation caveat below before using it. |

Test dependencies (the `packages/` folder is git-ignored):

```bash
mkdir -p packages
git clone https://github.com/nvim-lua/plenary.nvim.git packages/plenary.nvim
git clone https://github.com/nvim-tree/nvim-web-devicons.git packages/nvim-web-devicons
```

Run `make lint` and `make test` before every commit.

## Code style

- Lua files are indented with **tabs** (`.editorconfig`). Keep tabs.
- `.stylua.toml` still says `indent_type = "Spaces"`, so `make fmt` would convert the code to spaces. Don't run it on the whole tree unless that config has been fixed; match the surrounding style by hand instead.
- Max line width 120, double quotes preferred.
- `vim` is a known global for luacheck; `Buffon` is declared in `.luacheckrc`. Don't add new globals.

## Neovim compatibility

- Supported versions are those in the `neovim_version` matrix of `.github/workflows/default.yml` (currently 0.10.4 to 0.13.0).
- Never break older supported versions. When Neovim removes or renames an API or event, detect it at runtime and fall back. Example: `BufModifiedSet` was removed in 0.13, so `maincontroller.lua` checks `vim.fn.exists("##BufModifiedSet")` and otherwise uses `OptionSet` with pattern `modified`.
- When a new Neovim version is released, add it to the CI matrix in its own `chore:` commit.
- Check `:help news`, `:help deprecated` and `:help vim_diff` in the new runtime when a release breaks something.

## Git workflow

- Integration branch: **develop**. Release branch: **main**.
- Branch from `develop` with a prefix: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/`.
- Commits and PR titles follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:`).
- Open pull requests against **develop**, never against `main`.
- Keep PRs small, with few commits.
- Don't add `Co-Authored-By` trailers for AI agents to commits.
- Don't push, open PRs, merge, tag or release unless the maintainer asks you to.

## Release process

Done by the maintainer (an agent may run it when asked). Versions are dates: `vYYYY-MM-DD`.

1. PR from `develop` to `main` titled `release: vYYYY-MM-DD`.
2. Merge it once CI passes.
3. Tag and release the merge commit on `main` with generated notes:
   ```bash
   git checkout main && git pull
   gh release create vYYYY-MM-DD --target main --generate-notes
   ```
4. Merge `main` back into `develop` so the release merge commit doesn't appear in later PRs.
