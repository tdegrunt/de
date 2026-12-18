# de

A share-nothing development environment for every git worktree.

Each checkout of a repository, the main one and every
[worktree](https://git-scm.com/docs/git-worktree), runs in its own
devcontainer with its own database, services, volumes and network. Nothing is
shared, so you can work on, and run the tests of, several branches at once.

- `de procs` runs all your app's processes (`Procfile.dev`) in the container.
- `de code` opens the checkout in VS Code inside the same container, if you
  want an editor too.
- `de new` and `de rm` make and remove a worktree with its environment, from
  any terminal. In [Orca](https://www.onorca.dev) or
  [Rex](https://www.superlogical.com/rex), `de procs` and `de site` open their
  own tab.

## Install

Needs Docker ([OrbStack](https://orbstack.dev) recommended), Node and Git
2.48 or later.

```sh
curl -fsSL https://raw.githubusercontent.com/tdegrunt/de/main/install.sh | sh
```

Make sure `~/.local/bin` is on your PATH, then set up a repository:

```sh
de init ~/code/myapp    # or `de init` from inside it
```

Adapt the files it adds in `.devcontainer/` to your app, commit them, and
start with `de up`.

## Commands

| Command | |
| --- | --- |
| `de new <branch>` | Create a worktree for a branch and start its environment. `--copy-data` starts it with a copy of the data of the environment it branches off |
| `de up` | Create or start this checkout's environment. `--rebuild` after changing `.devcontainer/` |
| `de exec <cmd>` | Run a command in it, e.g. `de exec bin/rails test` |
| `de kamal <args>` | Run Kamal in it (`bin/kamal`, else the Gemfile's, else `kamal`), e.g. `de kamal deploy -d staging`, with a Docker config of its own |
| `de procs` | Run the processes from `Procfile.dev` in [dekit](https://dekit.run)'s mprocs, each in the container |
| `de code [checkout]` | Open a checkout in VS Code inside its devcontainer (`CODE=cursor` for another editor) |
| `de start` | `de code`, then `de procs` |
| `de site [subdomain]` | Open the app in a browser |
| `de db [database]` | Open the database in your database app, e.g. TablePlus, as `config/database.yml` connects to it |
| `de status` | Name, kind, containers, health and URLs |
| `de down` | Remove an ephemeral environment, or stop a persistent one (`main`, `develop`, …) keeping its data |
| `de rm [checkout]` | Remove a worktree with its ephemeral environment, keeping the branch. Refuses uncommitted changes unless `--force` |
| `de prune` | Remove environments whose worktree or branch is gone, or whose checkout is on another branch now (`de up` removes the first kind itself). `--all` for every repository's |
| `de init [repo]` | Set up a repository |
| `de update [repo]` | Update a repository's `bin/de` |
| `de upgrade` | Update de itself |
| `de skill` | Link de's skill for coding agents into `~/.claude/skills` and `~/.agents/skills` (the installer does) |

Each repository gets its own copy of the script as `bin/de`, so
`bin/de <command>` works too, without de installed.

## Coding agents

Agents such as Claude Code and Codex need to know to run tests through
`bin/de exec`, not with the Mac's Ruby or Node. de tells them twice:

- `de init` and `de update` keep a short section in the repository's
  `AGENTS.md` and `CLAUDE.md`, which every agent loads.
- `de skill` links [de's skill](skills/de/SKILL.md), with the commands and
  what not to run, into the folders agents load skills from.

## More

Setting up a repository, persistent and ephemeral environments, copying data,
secrets, system tests and your own tools in every environment: see
[docs/details.md](docs/details.md).

## License

MIT, see [LICENSE](LICENSE).
