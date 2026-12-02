---
name: update-ruby-and-gems
description: Upgrade this project to the latest stable Ruby (via asdf, pinned in .tool-versions) and then run ./update_gems.sh to update all gems, commit, push and open a PR. Use when the user asks to "update ruby", "upgrade ruby and gems", "update packages", or "/update-ruby-and-gems".
---

# Update Ruby and gems

Invoking this skill is the user's explicit instruction to commit, push and open a PR for
this update (`update_gems.sh` does that itself). Do not commit or push anything outside
the steps below.

Ruby is managed by **asdf**, and the version is pinned in `.tool-versions` (`ruby X.Y.Z`).
The desired result matches past history: one branch / PR containing
`⬆️ upgrade packages` followed by `⬆️ upgrade ruby to X.Y.Z`.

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
upgrade: skip to step 4 and just run `./update_gems.sh`.

If the upgrade is a **major or minor** bump (e.g. 4.0.x → 4.1.x), confirm with the user
before continuing; patch bumps proceed without asking.

## 3. Install the new Ruby

```bash
asdf install ruby "$latest"      # no-op if already installed
ASDF_RUBY_VERSION="$latest" ruby -v
```

Do **not** edit `.tool-versions` yet (see step 4 for why).

## 4. Update gems under the new Ruby

Run the script with the new Ruby selected via the env var, so `bundle update` resolves
gems against it while `.tool-versions` is still untouched:

```bash
ASDF_RUBY_VERSION="$latest" ./update_gems.sh
```

(If there is no Ruby upgrade, just run `./update_gems.sh`.)

The script deletes `Gemfile.lock`, runs `bundle update --all` and `bundle clean`, and if
anything changed it creates branch `update_packages_<timestamp>`, commits
`⬆️ upgrade packages`, pushes, creates a PR and opens it in the browser.
If nothing changed it prints `✅ No changes to commit. Exiting.` and stays on `main`.

Run it with a long timeout (up to 10 minutes). If it fails, show the error output to the
user and stop — do not try to clean up branches or force anything.

## 5. Commit the Ruby version bump (only if Ruby was upgraded)

Update `.tool-versions`:

```bash
asdf set ruby "$latest"
git diff .tool-versions
```

Then:

- **If `update_gems.sh` created a branch** (current branch is `update_packages_*`):
  ```bash
  git add .tool-versions
  git commit -m "⬆️ upgrade ruby to $latest"
  git push
  ```
  The commit goes into the existing PR.
- **If `update_gems.sh` made no changes** (still on `main`):
  ```bash
  git switch -c "update_ruby_$(date +%Y%m%d%H%M%S)"
  git add .tool-versions
  git commit -m "⬆️ upgrade ruby to $latest"
  git push --set-upstream origin "$(git branch --show-current)"
  gh pr create --title "⬆️ upgrade ruby to $latest" --body "Upgrade Ruby from $current to $latest."
  ```

Use the commit-message attribution required by the current session, if any.

## 6. Report

Tell the user:
- Ruby: `current` → `latest` (or "already latest").
- Whether gems changed, and the PR URL.
