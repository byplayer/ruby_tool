---
name: update-ruby-and-gems
description: Upgrade this project to the latest stable Ruby (via asdf, pinned in .tool-versions) and then run ./update_gems.sh to update all gems, commit, push and open a PR. Use when the user asks to "update ruby", "upgrade ruby and gems", "update packages", or "/update-ruby-and-gems".
---

# Update Ruby and gems

Invoking this skill is the user's explicit instruction to commit, push and open a PR for
this update (`update_gems.sh` does that itself). Do not commit or push anything outside
the steps below.

Ruby is managed by **asdf**, and the version is pinned in `.tool-versions` (`ruby X.Y.Z`).
Use `/opt/homebrew/bin/gh` (not `gh`) for any GitHub CLI call.

## 1. Preconditions

- `git status --porcelain` must be empty and the current branch must be `main`.
  If not, stop and tell the user.
- `git pull` to make sure `main` is up to date.

## 2. Find the latest stable Ruby

```bash
asdf plugin update ruby          # refresh ruby-build definitions
current=$(awk '$1=="ruby"{print $2}' .tool-versions)
latest=$(asdf latest ruby)       # stable only (no preview/rc/dev)
echo "current=$current latest=$latest"
```

Sanity-check that `latest` looks like `X.Y.Z`. If `latest` equals `current`, there is no Ruby
upgrade: skip to step 4.

If the upgrade is a **major or minor** bump (e.g. 4.0.x → 4.1.x), confirm with the user
before continuing; patch bumps proceed without asking.

## 3. Update .tool-versions and install

```bash
asdf set ruby "$latest"          # rewrites .tool-versions
git diff .tool-versions
asdf install                     # installs the versions listed in .tool-versions
ruby -v                          # must print $latest
bundle -v                        # make sure bundler works under the new Ruby
```

If `ruby -v` does not show `$latest`, or `bundle -v` fails, show the output to the user and
stop.

## 4. Update gems

```bash
./update_gems.sh
```

Run it with a long timeout (up to 10 minutes).

The script deletes `Gemfile.lock`, runs `bundle update --all` and `bundle clean`, and if
anything changed (including the `.tool-versions` bump from step 3) it creates branch
`update_packages_<timestamp>`, runs `git add .`, commits `⬆️ upgrade packages`, pushes,
creates a PR and opens it in the browser. If nothing changed it prints
`✅ No changes to commit. Exiting.` and stays on `main`.

If it fails, show the error output to the user and stop. Don't clean up branches or force
anything.

## 5. Report

Tell the user:
- Ruby: `current` → `latest` (or "already latest").
- Whether gems changed, and the PR URL.
