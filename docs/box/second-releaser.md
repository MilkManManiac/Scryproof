# Releasing from Linux (Matt)

Wes, 2026-12-01: "let's find out the best way to let Matt have full access to
send and push live."

This is how Matt runs a release from his own Linux machine. It is the same
`scripts/release.sh` Wes runs on Windows, same steps, same order: changelog
check, gate (typecheck and tests), sign the client, commit, push to GitHub,
push to the box, `bonesdeploy deploy`, check the box. The only difference is
that on Linux the ship step (`scripts/ship.sh`) runs straight from your
checkout instead of hopping into WSL. It should also work on macOS; nobody has
tried.

You log in to the box as the limited `git` deploy account, never as root.

Anything marked *guess* below was not checked; confirm it with Wes before
relying on it.

## 1. Install

- **Node 24** (the repo pins `24.19.0` in `.node-version`; `package.json` says
  `>=22`). Any version manager that reads `.node-version` works.
- **Rust** through rustup. `scripts/ship.sh` runs `. ~/.cargo/env` first, which
  is where rustup puts it.
- **bonesdeploy v0.8.7**, Alex's deploy tool (github.com/AlextheYounga/bonesdeploy):

      sudo apt install build-essential pkg-config libssl-dev
      cargo install --locked --git https://github.com/AlextheYounga/bonesdeploy --tag v0.8.7 bonesdeploy

  That is the version and the command that worked under WSL
  (`docs/for-alex-updates.md`, item 9).
- git, curl, ssh: the usual.

## 2. Clone and remotes

    git clone https://github.com/MilkManManiac/Scryproof.git scryproof
    cd scryproof
    npm ci
    git remote add production git@<box host>:/home/git/scryproof.git

`origin` is GitHub. `production` is the bare repo on the box; the host is the
`BOX_HOST` line of Wes's `.env.box` (see `infra/box/README.md` step 1 and
`docs/box/if-the-pc-dies.md`). The clone must live on a normal Linux
filesystem: bonesdeploy has to chmod files in `infra/`.

*Guess:* bonesdeploy also needs its local site settings (the `BONES_*` values:
host, deploy user, template `custom`, `web_root = web/dist`), which are not in
git. Ask Wes for a copy of the bonesdeploy config from his WSL clone
(`~/scryproof`) and put it at the same place in yours.

## 3. Keys, where they sit, and their permissions

| File | What | Permissions |
|---|---|---|
| `~/.ssh/scryproof` | **Your own** SSH private key. `scripts/ship.sh` pushes with `ssh -i ~/.ssh/scryproof`, so it must have this name. Make a fresh one (`ssh-keygen -t ed25519 -f ~/.ssh/scryproof`) and send Wes the `.pub` half. | `600` (folder `~/.ssh` `700`) |
| `~/.scryproof/update-key.pem` | The desktop-update signing key, the same one Wes signs with. Wes shares it through Bitwarden. Anyone holding it can push code to every installed desktop app. | `600` (folder `~/.scryproof` `700`) |

If the signing key is missing when you release, `make-update.mjs` makes a new
one, sees it does not match the key baked into the apps, and stops before
anything is committed. Delete that stray key and put the real one in.

Never copy either file into the repo, a chat, or an agent session.

## 4. `.env.box`

A gitignored file in the repo root with four lines: `BOX_HOST`, `BOX_PORT`,
`BOX_USER`, `BOX_KEY` (`infra/box/README.md` step 1). The release does **not**
read it. The scripts that do (`box.sh` and the `publish-*` scripts) log in as
root, so they will not work for you. You only need it for the box address.

## 5. Run a release

From a clean `main` that has what you want to ship:

    bash scripts/release.sh

It refuses to start if the tree has uncommitted changes or the newest entry in
`web/src/changelog.ts` is not dated today (`SKIP_NOTES=1` for a release nobody
would notice). `bash scripts/release.sh --check-only` runs just the gate.

Release from `main`: `ship.sh` pulls `origin main` and pushes `main` to the box.

## 6. What a good run prints

    Gate: typecheck and tests before anything is signed.
    ... typecheck and test output ...
    Gate passed.
    ... the web build ...
    deploy exit=0, N lines
    ... the last 6 lines of the bonesdeploy log ...
    {"ok":true,...}
    The box is serving client <version>.

Then GitHub has a new commit "Signed desktop client <version>". The full
deploy log is in `~/deploy.log`. Anything else at the end (a non-zero
`deploy exit`, "The box is serving X, not Y") means stop and look.

## 7. Roll back

The `git` account may run four `bonesremote` commands through sudo and
nothing else (`infra/.framework/src/bonesinfra/assets/sudoers/bonesdeploy.j2`).
To go back to the previous release:

    ssh -i ~/.ssh/scryproof git@<box host> sudo /usr/local/bin/bonesremote release rollback --site scryproof

`service restart`, `release drop-failed` and `release prune` take the same
`--site scryproof`. *Guess:* `bonesdeploy rollback` from your clone does the
same thing.

A rollback puts the server back; it does not un-sign the desktop client. The
box serves whichever `client.json` the rolled-back release has.

## 8. What this account can NOT do

These need root on the box and stay with Wes for now:

- Publishing the Windows installer: `scripts/publish-installer.sh`
- Publishing the Mac app: `scripts/publish-mac.sh`
- Publishing hosted games: `scripts/activities/publish.sh`,
  `scripts/activities/publish-pass-along.sh`, `scripts/publish-game-photos.sh`
- Unlocking the vault after a reboot: `scripts/unlock.sh`
- Anything through `scripts/box.sh`, and pulling backups (`scripts/backup-pull.sh`)
- `bonesdeploy server setup` / `site setup` / `secrets push`

If the box has rebooted and is still locked, a release cannot land: tell Wes.

## Wes's side (once)

1. Add Matt's `scryproof.pub` to `/home/git/.ssh/authorized_keys` on the box (the `git` account, not root).
2. Share `update-key.pem` with Matt through Bitwarden.
3. Confirm Matt can push to `main` on GitHub.
