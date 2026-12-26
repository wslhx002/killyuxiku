---
name: "github-repo-creator"
description: "Creates a public GitHub repo under account wslhx002, persists the ghp_ token, and initializes the main branch with a README. Invoke when the user asks to create, initialize, or delete a GitHub repo by name."
---

# GitHub Repo Creator

One-click flow for creating a new public GitHub repository under the `wslhx002` account,
persisting the working `ghp_` token across credential stores, and initializing a real `main`
branch with a first README commit.

## When to invoke

- User says "创建一个叫 X 的仓库" / "create a repo named X" / "建仓库 X".
- User asks to initialize the `main` branch of an empty repo.
- User asks to delete a repo (see "Deleting a repo").
- Any request to create a GitHub repository in this workspace's environment.

## Environment facts (this sandbox)

- `gh` CLI is installed at `/usr/bin/gh` (v2.x).
- Two credential stores are used, and **both get reset to a permissionless `ghu_` token on each new session**:
  - `~/.config/gh/hosts.yml` — key `oauth_token` under `github.com`.
  - `/run/shared/git/credentials` — line format `https://x-access-token:<TOKEN>@github.com`.
- `gh auth login --with-token` fails validation because it requires the `read:org` scope;
  **do not use it**. Instead pass the token via the `GH_TOKEN` environment variable.
- The working token is a classic `ghp_` token with scopes `repo` (and `delete_repo` for deletions).
  The `read:org` warning from `gh auth status` is harmless and can be ignored.
- Proxy env vars (`HTTP_PROXY`/`HTTPS_PROXY` → `http://127.0.0.1:18080`) are already set; `gh` and
  `curl` pick them up automatically.
- The workspace `git` root may be a real project (e.g. VoxelCraft). Workspace sync can wipe
  untracked dirs such as `.trae/`; recreate this skill file if it disappears.

## Token resolution order

Run this to find a usable token (must be `ghp_` with scope `repo`):

```bash
TOKEN=$(sed -n 's#.*oauth_token: \(.*\)#\1#p' ~/.config/gh/hosts.yml 2>/dev/null | head -1)
[ "${TOKEN:0:4}" = "ghp_" ] || TOKEN=$(sed -n 's#.*x-access-token:\([^@]*\)@github.com.*#\1#p' /run/shared/git/credentials 2>/dev/null | head -1)
```

Verify scope with:

```bash
curl -sS -I -H "Authorization: token $TOKEN" https://api.github.com/user | grep -i '^x-oauth-scopes:'
```

- If header contains `repo` → usable.
- Otherwise → the persisted token was reset to `ghu_`. **Ask the user to paste the `ghp_` token again**,
  then continue. (Tell them to regenerate at https://github.com/settings/tokens with `repo`
  plus `delete_repo` if deletions are needed.)

## The full create flow

Replace `REPO` with the requested repo name. Run as one script so `GH_TOKEN` propagates:

```bash
set -e
TOKEN='<the ghp_ token>'          # from resolution above; never print it in full
export GH_TOKEN="$TOKEN"

# 1. Persist token to both stores (survives within this session)
mkdir -p ~/.config/gh
cat > ~/.config/gh/hosts.yml <<EOF
github.com:
    user: wslhx002
    oauth_token: $TOKEN
    git_protocol: https
EOF
chmod 600 ~/.config/gh/hosts.yml
sed -i -E "s#(https://x-access-token:)[^@]*(@github.com)#\1$TOKEN\2#" /run/shared/git/credentials 2>/dev/null || true

# 2. Create the public repo
gh repo create "$REPO" --public

# 3. Initialize a real main branch (empty repos have no branches)
ID=$(gh api user --jq '.id')
NAME=$(gh api user --jq '.login')
EMAIL="${ID}+${NAME}@users.noreply.github.com"
WORK="/tmp/${REPO}-init"
mkdir -p "$WORK" && cd "$WORK"    # NOTE: do not rm -rf a variable path; delete contents only
git init -q -b main
git config user.name "$NAME"
git config user.email "$EMAIL"
printf '# %s\n' "$REPO" > README.md
git add README.md
git commit -q -m "Initial commit"
git remote add origin "https://github.com/wslhx002/${REPO}.git"
git push -u origin main

# 4. Verify & report
gh api "repos/wslhx002/${REPO}" --jq '{full_name, html_url, visibility, default_branch}'
gh api "repos/wslhx002/${REPO}/branches" --jq '.[].name'
```

## Deleting a repo (test cleanup)

Deletion requires the extra `delete_repo` scope; the token must have both `repo` and `delete_repo`.

```bash
export GH_TOKEN="$TOKEN"
gh repo delete wslhx002/<REPO> --yes
gh api repos/wslhx002/<REPO>   # expect HTTP 404 = gone
```

If the token lacks `delete_repo`, fall back to hiding it:

```bash
gh api -X PATCH repos/wslhx002/<REPO> -f private=true -F archived=true
```

## Visibility / init defaults

- Default to **public** and **initialize `main` with a README**, matching the established user
  preference in this workspace. If the user explicitly asks for private or no init, follow that.
- If asked only to create (no init), stop after step 2 and offer to initialize `main`.

## Reporting

Return to the user: repo URL (`https://github.com/wslhx002/<REPO>`), visibility, default branch,
and whether `main` was initialized. Remind the user that the token was re-persisted for this session
and that they can revoke it anytime at https://github.com/settings/tokens.

## Security notes

- Never echo the full token in tool output; show only prefix + length when confirming (e.g. `ghp_...`).
- The token lives in plaintext in `hosts.yml` and the git credential store; this is the sandbox's
  existing behavior, not a new exposure.
