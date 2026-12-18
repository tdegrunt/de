# de: details

The [README](../README.md) covers installing and the commands. This is the rest.

## Installing

This clones the repository to `~/.local/share/de` (`DE_HOME`), or updates it
when it's already there, and links `~/.local/bin/de` (`BIN_DIR`) to its
`bin/de`. Arguments go on to `de`, so this also sets up the repository you're
in:

```sh
curl -fsSL https://raw.githubusercontent.com/tdegrunt/de/main/install.sh | sh -s -- init
```

To update it later, run `de upgrade` (or the installer again), then
`de update` in a repository to update its `bin/de`.

Working on de itself, link your own checkout instead:
`ln -sfn ~/Developer/entdec/de/bin/de ~/.local/bin/de`.

`~/.local/bin` has to be on your PATH, e.g. in `~/.zshrc`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

`de` then sets repositories up, and runs any other command with the `bin/de`
of the checkout you're in: `de up`, `de exec bin/rails test`, `de code main`.
That replaces an alias like `alias de='"$(git rev-parse --show-toplevel)/bin/de"'`:
remove it, as an alias takes precedence over the PATH. A shorthand to open a
checkout in VS Code still works as `alias vc='de code'` (`vc main`).

Needs Docker (OrbStack, Docker Desktop or another), Node (for
`npx @devcontainers/cli`, unless `devcontainer` is installed), Git 2.48 or
later, and jq when you have a `~/.config/de/config.json`. With
[OrbStack](https://orbstack.dev), every service is reachable from the Mac by
name (see [Kinds](#kinds)); with other Docker runtimes, publish a port to reach
it.

## Setting up a repository

```sh
de init ~/code/myapp    # or `de init` from inside it
```

- Named after the main checkout's folder, lowercased with anything but
  letters, digits and dashes replaced: `~/code/myapp` becomes `myapp`. That
  name is `ENV_REPO` in `env.conf`, the start of every environment's name
  (see [Kinds](#kinds)). Give it another with `--name`, which you need when
  two repositories have folders of the same name, as their environments
  would otherwise get the same names and share containers and volumes:

  ```sh
  de init ~/code/acme/server --name acme
  de init ~/code/globex/server --name globex
  ```

  The name is kept from then on: `de update` reads it from `env.conf`. To
  rename a repository later, run `bin/de down` in each of its checkouts
  first, then change `ENV_REPO` in `env.conf` (and `"name"` in
  `devcontainer.json`). `de init --name` refuses to, unless `--force` is
  given, which replaces the repository specific files with the template too.
- Always updated: `bin/de`. Don't change it in a repository, change it here
  and run `de update` there. It's `de init` for a repository that's set up
  already: it refuses one that isn't.
- Copied once, then the repository's own: everything in
  [template/](template/), `.devcontainer/` (`env.conf`, `devcontainer.json`,
  `docker-compose.yml`, `postStart.sh`), `.worktreeinclude` and `orca.yaml`.
  `--force` replaces them with the template again. `@REPO@` becomes the
  repository's name, `@UP_COMMAND@` how it prepares its test database. A
  repository that had a devcontainer before keeps its own
  `devcontainer.json`: `de init` warns, and `bin/de up` refuses to start,
  until its `dockerComposeFile` is `docker-compose.yml` and its
  `workspaceFolder` `/workspaces${localWorkspaceFolder}`, as in the template.
  Move what its old compose file and Dockerfile did into
  `docker-compose.yml` and `postStart.sh`, then remove them.
- `.devcontainer/.env`, `.devcontainer/de-host/` and `mise.local.toml` are
  added to its `.gitignore`.
- A section for coding agents, between `<!-- de -->` and `<!-- /de -->`, is
  added to its `AGENTS.md` and `CLAUDE.md`, or updated there: run commands
  through `bin/de exec`, make and remove worktrees with `bin/de new` and
  `bin/de rm`. Without either file, it writes an `AGENTS.md` with it and a
  `CLAUDE.md` that imports it (`@AGENTS.md`). Write your own instructions
  outside the markers, as `de update` replaces what's between them.

Then adapt, commit, and `bin/de up`:

- `env.conf`: `ENV_REPO`, `PERSISTENT_BRANCHES`, `PRIMARY_BRANCHES`,
  `SELENIUM_URL` and `UP_COMMAND`.
- `docker-compose.yml`: the services. Keep the `x-env-labels` anchor on every
  service, volume and network, the two `/workspaces` mounts of the `app`
  service, and `restart: ${ENV_RESTART:-no}`.
- `devcontainer.json`: the features. Keep `./de-host`, `initializeCommand`
  and `workspaceFolder`.
- `postStart.sh`: how the app installs its dependencies and prepares its
  databases.

## Kinds

The branch decides the kind (`PRIMARY_BRANCHES` and `PERSISTENT_BRANCHES` in
`env.conf`):

- **Persistent**: the primary branches `main` and `master`, and e.g.
  `staging` and `develop`. Their data survives restarts and `bin/de down`,
  and `bin/de prune` never touches them.
- **Ephemeral**: any other branch. They start from an empty database, filled
  only from the repository's schema, migrations and seeds (or a copy of
  another environment's data, see [Copying data](#copying-data)), and are
  removed completely when the worktree is done.

An environment is named `<repo>-<branch>` (`ENV_REPO` in `env.conf`, the
branch lowercased with anything but letters, digits and dashes replaced), e.g.
`myapp-fix-login`, or just `<repo>` for a primary branch, e.g. `myapp`. That's
its Docker Compose project, and
every container, volume and network carries the labels `dev.env.name`,
`dev.env.kind`, `dev.env.branch`, `dev.env.path` and `dev.env.gitdir`.
Cleanup selects by these labels only. No host ports are published. With
OrbStack, services are reachable from the Mac as `<service>.<env>.orb.local`,
e.g. `postgres.myapp-fix-login.orb.local:5432`, and the app of `myapp` as
`app.myapp.orb.local`.

## Running commands

| Command | |
| --- | --- |
| `bin/de new <branch>` | Create a worktree next to the main checkout (`<repo>-<branch>`) and start its environment. Existing local or remote branches are checked out, new ones start from the default branch (`--from <ref>` for another). `--copy-data` to start with a copy of another environment's data, see [Copying data](#copying-data). `--no-trust` as for `up` |
| `bin/de up` | Create or start this checkout's environment and prepare its databases. `--rebuild` after changing `.devcontainer/`. Trusts the checkout's mise config on the host, `--no-trust` skips that |
| `bin/de exec <cmd>` | Run a command in it, in the same directory relative to the checkout, e.g. `bin/de exec bin/rails test` |
| `bin/de kamal <args>` | Run Kamal in its devcontainer from the checkout root (`bin/kamal`, else the Gemfile's with `bundle exec`, else `kamal` on its PATH) with `DOCKER_CONFIG` at `~/.docker-kamal` (in the container), whose `config.json` stores Kamal's registry logins itself: the credential helper VS Code's Dev Containers puts in `~/.docker/config.json` only works while VS Code is attached, so `docker login` fails in other terminals. Its `buildx` and `contexts` link to `~/.docker`'s, so Kamal's builders stay the same |
| `bin/de status` | Name, kind, containers, health and URLs |
| `bin/de site [subdomain]` | Open the app at `https://[<subdomain>.]app.<env>.orb.local`, at `SITE_SUBDOMAIN` from `env.conf` unless one is given: in Orca's browser from an Orca terminal, else (or with `--external`) the default browser, through `rex open` from a Rex terminal. `--print` prints the URL, `--close` closes the Orca tab or Rex pane it ran in |
| `bin/de db [database]` | Open the development database in the Mac's app for `postgresql://` or `mysql://` URLs, e.g. TablePlus, e.g. `postgresql://postgres:postgres@postgres.myapp.orb.local/myapp_development`. The connection comes from `config/database.yml`, read by `bin/rails` in the container, so ERB and `DATABASE_URL` count; its host, a service like `postgres`, becomes OrbStack's domain for it. Each environment gets a color of its own (`statusColor`), the same every time. `[database]` for another one than primary, `--print` prints the URL |
| `bin/de procs` | Run the processes from `Procfile.dev` in [dekit](https://dekit.run)'s mprocs on the Mac, each through `bin/de exec`, starting the environment first if needed. From an Orca or Rex terminal it opens a tab `procs` for it in this checkout, `--here` runs it in the terminal itself. Stopping a process types Ctrl-C into it, so it stops in the container too. Other options go to mprocs. Needs [dekit](https://dekit.run) (`brew install dekit`), the next version of mprocs, or mprocs itself |
| `bin/de start` | `bin/de code`, then `bin/de procs` |
| `bin/de code [checkout]` | Open a checkout in VS Code inside its devcontainer, starting the environment first if needed. Takes a branch, environment name, worktree folder name or a path in it. `CODE=cursor` for another editor |
| `bin/de down` | Ephemeral: remove it with its data. Persistent: stop it, keeping the data (`--destroy-persistent` deletes it after typing the name) |
| `bin/de rm [checkout]` | Remove a worktree and its ephemeral environment with its data: this one, or the checkout a branch, environment name, worktree folder name or path names, as for `code`. The branch is kept. Refuses the main checkout and a persistent environment's worktree, and one with uncommitted changes unless `--force`, which loses them |
| `bin/de prune` | Remove ephemeral environments whose worktree or branch is gone, or whose checkout is on another branch now. `bin/de up` removes the first kind itself, and warns about the second, as switching back would want its data. `--all` for every repository's, also as `de prune --all` from anywhere. `--yes` skips the prompt |
| `de init [repo]` | Set up a repository (default the current one), see [Setting up a repository](#setting-up-a-repository). `--name <name>` for its `ENV_REPO`, `--force` to replace its repository specific files with the template |
| `de update [repo]` | Update a set-up repository's `bin/de` and add new template files, keeping its name. Takes `--name` and `--force` as `init` does |
| `de upgrade` | Update de itself, a `git pull` of the copy `de` runs from |

`init`, `update` and `upgrade` are run by `de`, the de repository's copy.
Any other `de <command>` does the same as `bin/de` from anywhere inside a
checkout. Every command prints the docker and devcontainer commands it runs.

## Worktrees and folder layout

Worktrees can live next to the main checkout or anywhere else, e.g.

```
~/code/myapp                     main checkout (main, persistent)
~/code/myapp-develop             worktree (develop, persistent)
~/workspaces/myapp/<name>        other worktrees (ephemeral)
```

Inside the container a checkout is mounted at `/workspaces/<host path>`,
together with the repository's `.git`, and `/workspaces/<repo>` links to it.
Worktrees use relative paths (`git config worktree.useRelativePaths true`,
set by `bin/de up`), so their `.git` link resolves inside the container too.

To make worktrees with plain git:

```sh
bin/de new fix-login     # git worktree add ../myapp-fix-login + bin/de up
cd ../myapp-fix-login
bin/de exec bin/rails test
bin/de code              # open in VS Code
bin/de rm                # removes the environment, then the worktree
cd -
bin/de prune             # catches anything removed without bin/de rm,
                         # as the next bin/de up of the repository does
```

`git worktree add` followed by `bin/de up` works the same, and so does
`bin/de down` followed by `git worktree remove`.

### Orca and Rex

[Orca](https://www.onorca.dev) makes the worktrees itself and runs the hooks
in `orca.yaml`: `bin/de up` when it creates one, `bin/de down` before it
removes one. [Rex](https://www.superlogical.com/rex) is a terminal without
worktrees of its own, so use `bin/de new` and `bin/de rm` there, e.g. with a
shell function that opens a Rex session for the new worktree:

```sh
wt() {
  local repo dir
  repo="$(git rev-parse --show-toplevel)" || return
  dir="$(dirname "$repo")/$(basename "$repo")-${1//\//-}"
  "$repo/bin/de" new "$1" "$dir" && rex new "$(basename "$repo")-$1" -c "$dir" -- claude
}
```

In either, `bin/de procs` opens a tab of its own and `bin/de site --close`
closes the tab or pane it ran in.

### Copying data

A new worktree can start with a copy of the data of the environment it
branches off, instead of an empty database:

```sh
bin/de new short-links --copy-data                  # every service but app
bin/de new short-links --copy-data=postgres,redis   # only these
bin/de new short-links --copy-data --copy-data-from develop
```

It copies the named volumes of those services (`postgres-data` and
`redis-data` in the template) from the environment of the checkout of the
branch the new one starts from: the default branch, or `--from`. For an
existing branch, that's this checkout's, and `--copy-data-from` picks any
other checkout, like `bin/de code` does. The copies belong to the new
environment, so `bin/de down` removes them with it, and `bin/de up` then
runs the branch's pending migrations on them.

For a consistent copy, the services whose data is copied are stopped in the
source environment meanwhile, and started again afterwards. `bin/de new`
asks first when they're running, `--yes` skips that. A service needs a named
volume to be copied: a repository set up before `redis-data` was in the
template adds it to its `docker-compose.yml` itself. The same goes for
`init: true` on the `app` service, which reaps finished processes instead
of leaving zombies; `bin/de up --rebuild` applies it.

To open worktrees from Orca in VS Code inside their devcontainer, set the
terminal command of VS Code under Settings → Open In to `de code`. Orca adds
the worktree's path, and `de code <path>` opens the checkout that path is in.

The same works for the database: an Open In entry running `de db` opens the
worktree's database, e.g. in TablePlus or TablePro.

## Coding agents

The section `de init` and `de update` keep in `AGENTS.md` and `CLAUDE.md`
(see [Setting up a repository](#setting-up-a-repository)) is short and always
loaded. The rest is in de's skill, [skills/de/SKILL.md](../skills/de/SKILL.md),
which agents load when they work in a repository with `bin/de`. `de skill`
links it into `~/.claude/skills` (or `$CLAUDE_CONFIG_DIR/skills`) and, when
`~/.agents` or `~/.codex` exists, `~/.agents/skills`, for Codex and other
agents. The installer runs it, and `de upgrade` again. Being links, they
follow de's updates. `de skill --remove` removes them.

Agents running inside a devcontainer don't get the skill, as the container's
`~/.claude` is its own (see [Your own tools](#your-own-tools)). There they run
commands directly, as the section says.

## Local files and secrets

Ignored files listed in `.worktreeinclude`, like `.envrc` and
`mise.local.toml`, are copied (never linked) from the main checkout into new
worktrees by `bin/de up`. Secrets the container needs, such as a package
registry token for `bundle install`, go in `mise.local.toml`:

```toml
[env]
BUNDLE_RUBYGEMS__PKG__GITHUB__COM = "..."
```

mise on the Mac refuses a checkout's config until it's trusted, and
`bin/de` runs commands there through it too, like `npx`. So `bin/de up`
trusts the checkout's `mise.toml` and `mise.local.toml` on the host, as
`postStart.sh` does in the container. Trust lets a config set environment
variables and run code, so pass `--no-trust` to `bin/de up` or `bin/de new`
for a branch you don't trust yet, and trust it yourself with `mise trust`.

## System tests

System tests use the environment's own headless Selenium container
(`SELENIUM_URL` in `env.conf`). To watch a failing test in a browser on the
Mac, start a Selenium there and override it for one command. That browser
reaches the test server at `app.<env>.orb.local`, so this needs OrbStack:

```sh
SELENIUM_URL=http://host.docker.internal:4444/ HEADLESS=0 bin/de exec bin/rails test:system
```

## Your own tools

Tools you want in every environment of every repository, but that aren't a
repository's business, such as coding agents, go in `~/.config/de/config.json`
on the Mac (`DE_CONFIG` for another file), see
[config.example.json](config.example.json):

```json
{
  "extensions": ["anthropic.claude-code", "openai.chatgpt", "kilocode.kilo-code"],
  "npm": ["@anthropic-ai/claude-code", "@openai/codex", "@kilocode/cli"],
  "features": {},
  "home": [".claude", ".codex", ".config/kilo", ".local/share/kilo"],
  "env": { "CLAUDE_CONFIG_DIR": "/home/vscode/.claude" }
}
```

- `extensions`: editor extensions, installed in the container by VS Code or
  Cursor whoever starts it.
- `npm`: packages installed globally into the image, so their commands work
  in every terminal and with `bin/de exec`.
- `features`: more devcontainer features, as in `devcontainer.json`.
- `home`: folders in the container's home directory that every environment
  shares, kept on the Mac in `~/.local/state/de/home/`. They survive rebuilds
  and `bin/de down`, so you log in to Claude Code, Codex and Kilo once, not
  once per environment. Separate from the Mac's own `~/.claude` and
  `~/.codex`.
- `env`: environment variables in the container. `CLAUDE_CONFIG_DIR` keeps
  Claude Code's `.claude.json` inside `~/.claude`, which a single file mount
  couldn't share safely.

`bin/de initialize` turns it into a local feature, `.devcontainer/de-host/`
(ignored), which `devcontainer.json` includes as `./de-host`. Without the file
the feature installs nothing. It's part of the image and the container, so a
change applies after `bin/de up --rebuild`, which keeps the data.
