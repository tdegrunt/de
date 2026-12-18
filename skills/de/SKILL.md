---
name: de
description: Use in any repository that has bin/de, before running its tests, Rails, Ruby, Node, bundler, database or other app commands, and before creating, switching or removing git worktrees or branches to work on. bin/de gives every checkout its own devcontainer, and commands must run through it.
---

# de: a development environment per checkout

A repository with `bin/de` gives every checkout, the main one and each git
worktree, its own devcontainer with its own database, services, volumes and
network. Nothing is shared, so several branches can run their tests at once.
Settings are in `.devcontainer/env.conf`, docs at
https://github.com/tdegrunt/de.

## Run commands through `bin/de exec`

On the host, run tests and every other app command through `bin/de exec`,
never with the host's Ruby, Node, bundler or database:

```sh
bin/de exec bin/rails test
bin/de exec bin/rails test test/system/some_test.rb
bin/de exec bundle exec standardrb
bin/de exec bin/rails db:migrate
```

- `bin/de exec` runs the command in the same directory relative to the
  checkout, so run it from where you'd run the command itself.
- If it says the environment isn't running, start it with `bin/de up` (the
  first time can take a few minutes) and check it with `bin/de status`.
- After a change to `.devcontainer/`, run `bin/de up --rebuild`, which keeps
  the data.
- In a Rails engine, run database commands from the repository root, not from
  `test/dummy`: only there does Rails include the engine's own migrations.
- Git, file edits and reading code need no container: run those on the host.
- Inside the devcontainer itself (the checkout is under `/workspaces/` and
  there's no Docker), run commands directly, without `bin/de`.

## Worktrees

Make a worktree with its own environment, and remove both when done:

```sh
bin/de new fix-login            # worktree ../<repo>-fix-login, environment started
bin/de new fix-login --copy-data  # starting with a copy of the data it branches off
bin/de rm                       # in the worktree: environment, then worktree
bin/de rm fix-login             # or name it from another checkout
```

- `bin/de new` waits until the environment is up, so commands can run in the
  worktree as soon as it returns.
- `bin/de rm` keeps the branch, refuses the main checkout and a persistent
  environment's worktree (`main`, `develop`, …), and refuses uncommitted
  changes. Never pass `--force` unless the user says to lose them.
- A plain `git worktree add` works too, followed by `bin/de up` there.
- When Orca made the worktree, Orca removes it too: don't run `bin/de rm`
  there unless asked.

## Other commands

`bin/de help` lists them all, with their options:

- `bin/de procs`: run `Procfile.dev`'s processes, in a tab of its own in Orca
  or Rex.
- `bin/de site`, `bin/de db`: open the app or its database. `--print` prints
  the URL instead, which is what an agent usually wants.
- `bin/de kamal <args>`: Kamal from the container.

## Don't

Unless the user asks, don't run `bin/de down --destroy-persistent`,
`bin/de prune`, or `docker` commands that remove containers, volumes or
networks: other checkouts' environments may be in use, and persistent ones
hold data that isn't recreated. `bin/de down` in a worktree of your own is
fine.
