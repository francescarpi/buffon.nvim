# Contributing

If you are interested in contributing to the development of Buffon, this document explains points to keep in mind. It is important that you read it carefully.

## 🌱 Development branch

The integration branch will always be **develop**. All pull requests should be directed to this branch.

Once the code is stable, the repository owner will merge the changes from *develop* to *main* to release a new version.

## 🔀 Pull Requests

1. Create a branch from **develop** named after the kind of change, for example `feat/<name>`, `fix/<name>`, `refactor/<name>`, `docs/<name>` or `chore/<name>`.
2. Open the pull request against **develop**, never against *main*.
3. Use a [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) title for the PR, for example `fix: support Neovim 0.13`.
4. Make sure the CI checks (tests on every supported Neovim version, and the linter) pass.
5. The repository owner reviews and merges it into *develop*.

## 🚀 Releases

Releases are made by the repository owner. Versions are named after the release date: `vYYYY-MM-DD` (for example `v2026-06-26`).

1. Open a pull request from **develop** to **main** titled `release: vYYYY-MM-DD`.
2. Wait for CI to pass and merge it.
3. Create the tag and the GitHub release on the resulting merge commit in *main*, with auto-generated release notes:

   ```bash
   git checkout main && git pull
   gh release create vYYYY-MM-DD --target main --generate-notes
   ```

4. Bring *main* back into *develop* so that the release merge commit does not show up in later pull requests:

   ```bash
   git checkout develop && git pull
   git merge main
   git push
   ```

## 🧩 Supported Neovim versions

The CI runs the tests against every version listed in the `neovim_version` matrix of `.github/workflows/default.yml`. When a new Neovim version is released, add it to that matrix. Code must keep working on all of them: when an API or event is removed in a newer version, detect it at runtime (for example with `vim.fn.exists("##EventName")`) instead of dropping support for older versions.

## 📝 Commits

Regarding commit messages, this project follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) convention. This means that commit messages must follow a specific structure to facilitate understanding of the project's history.

On the other hand, try to keep PRs as small as possible and with the fewest number of commits possible.

## 📚 API

All the code has been developed using objects (OOP), facilitating maintenance, debugging, and readability. In the [Project Structure](./?tab=readme-ov-file#project-structure) section, the functionality of each file is detailed. If you want to start analyzing the code, start with `init.lua`, which is where the plugin is configured and the different objects are instantiated, and continue with `maincontroller.lua`, which is responsible for orchestrating user actions and neovim events with the plugin logic.

## ✅ Tests & Linter

You are welcome to propose improvements, report bugs, or send pull requests. Keep in mind that for a PR to be accepted, it must pass the various CI checks, such as tests or the linter.

To run the tests locally, it is necessary to follow these steps:

```bash
cd buffon.nvim
mkdir packages
git clone https://github.com/nvim-lua/plenary.nvim.git packages/plenary.nvim
git clone https://github.com/nvim-tree/nvim-web-devicons.git packages/nvim-web-devicons
make test
```

And to run the linter:

```bash
make lint
```

## 🏗️ Project Structure

I have tried to organize the code in the best way I knew how, although it can surely be improved. Below I explain how it is structured:

* buffer.lua: Buffer object, where the properties of each buffer shown in the list are stored.
* bufferslist.lua: Manages the buffer list
* config.lua: Manages the configuration
* init.lua: Configures and starts the plugin.
* log.lua: Manages the logs (uses [plenary](https://github.com/nvim-lua/plenary.nvim))
* maincontroller.lua: Orchestrates user actions and events with the plugin logic
* page.lua: Manages a page
* pagecontroller.lua: Manages all pages
* storage.lua: Manages data persistence
* ui
  * mainwindow.lua: Buffon's main window
  * help.lua: Help window
  * window.lua: Object to display windows
* utils.lua: Various utilities

The `tests` folder includes the entire battery of tests for the plugin.

## 🛠️ Code Formatting

The code is formatted with [StyLua](https://github.com/JohnnyMorganz/StyLua) using the configuration in `.stylua.toml`: 2-space indentation, 120 columns and double quotes. Format your changes before opening a pull request:

```bash
make fmt
```

The indentation is also defined in the `.editorconfig` file, so most editors will pick it up automatically.

-----

> [!NOTE]
> I don't know the impact this plugin will have, but if it grows a lot or there is a lot of movement, I will be unable to maintain it and will need help from one or two maintainers.
