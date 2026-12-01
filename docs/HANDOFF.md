# Scryproof handoff

**LIVE 2026-10-25 ~18:58 ET, client 1792968983494 (Wes: "deply"). Built from (Wes, 2026-10-25: "get rid of the update we most recently did with queenies. they don't like it"):** the Queens auto-cross from 2026-10-22 is reverted in commit 0b72068 (`Queens.tsx`, `GameHead.tsx` help text, `.qn-cross.auto` style, the changelog note). New top What's new entry `2026-10-25-queens-your-crosses`. Web tests 582 pass, typecheck clean. Released with `scripts/release.sh`; health ok, box serves 1792968983494.

Living state. Update this at the end of every working session.

## Pick up here: Matt can release from Linux (2026-12-01)

Merged to main 2026-12-01 (branch `matt-release-access`). Found the same day: root's second authorized key is labelled mattmascolo@gmail.com, so Matt already has root; that same key was copied onto the `git` deploy account on Wes's word ("yes to add matt"; old list kept beside it as `authorized_keys.bak-2026-12-01`). Wes says Matt can push to main. Still to do: Wes shares the Bitwarden item "Scryproof update signing key" with Matt (that one only), and Matt's first dry run shows whether he needs a copy of the bonesdeploy settings. `release.sh` runs `ship.sh` straight from the checkout on Linux/macOS (Windows path unchanged, WSL as before), Matt's setup doc is `docs/box/second-releaser.md`, VISION rules 11 and 12 got a dated line; waits on Wes for the three one-time things in that doc's "Wes's side" (Matt's key on the `git` account, signing key via Bitwarden, GitHub push rights), then the merge; nothing deployed.

**LIVE 2026-11-08 ~03:29 ET, client 1794126426579 (Wes: "go ahead and deploy"):** attachments now serve HTTP byte ranges (206 / Accept-Ranges / 416), so channel videos play past the first ~2 s (they stalled because the player's `bytes=N-` request got the whole file from byte 0). `server/src/lib/byte-range.ts` + test; DM files are encrypted blobs decoded client-side, so untouched. Wes's two uncommitted edits (docs/box/if-the-pc-dies.md, scripts/loaf-collage.py) were stashed for the release and restored.

## Pick up here: Conveyor is live (2026-11-17)

**LIVE 2026-11-17 ~21:25 ET, client 1794968538312 (Wes: "yup good. ship it").** `conveyor-game` fast-forwarded into main at b2241d9; release.sh signed and committed 736adcf and deployed (deploy exit=0). `CONVEYOR.firstDay` and the What's new entry are both 2026-11-17.

- **Gate:** typecheck clean, server 421/421, web 591/591.
- **Checked on the live box, signed out:** `/api/health` 200 ok; `/api/conveyor/today` 401 "You are not signed in.", same as `/api/thrice/today` (it was 404 before the release); `/conveyor/apple.svg` 200 image/svg+xml; the served bundle has the Conveyor route and its What's new entry; box serves client 1794968538312. Not played on the live site.
- **Release from a tool shell:** `npm` and `make-update.mjs`'s `npm run build` fail with "not recognized" unless the node folder is first on PATH. What worked: `PATH="<node dir>:$PATH" npm_config_script_shell="C:/Program Files/Git/bin/bash.exe" bash scripts/release.sh`, run from the conveyor worktree with main checked out (`git checkout --ignore-other-worktrees main`) so Wes's two uncommitted files in the main checkout were never stashed; the main checkout's three signed-client files were then restored to HEAD.
- **Next:** Unzoom is specced and parked at `docs/SPEC-unzoom-game.md`, not started.

## Conveyor, a new daily game, built on branch `conveyor-game` (2026-11-17, before the release)

Built from `docs/SPEC-conveyor-game.md` (its Summary section has the details). Twenty things ride past on a belt once, then a minute to name them; server clock, server scoring, Today / All time board, share, `/conveyor` and `/belt`. Pictures: 409 Microsoft Fluent Emoji (flat, MIT) in `web/public/conveyor/`, names in `server/src/conveyor/bank.ts`. Matcher in `shared/src/match.ts` (meant to be shared with Unzoom later). Migration `0037_conveyor.sql`.

- **Shots:** `docs/shots/conveyor-start.png`, `conveyor-belt.png`, `conveyor-belt-phone.png`, `conveyor-recall.png`, `conveyor-result.png`, `conveyor-board.png`, `conveyor-board-all.png`.
- **Gate:** `release.sh --check-only` green: typecheck clean, server 421/421, web 591/591.
- **Waiting on Wes:** merge to main, the release (set `CONVEYOR.firstDay` and the What's new date to release day first), the name and commands. Unzoom (`docs/SPEC-unzoom-game.md`) was not started, on Wes's word.
- **Nothing was deployed** (at that point; see above).

## Pick up here: the product proposal is on main; Wes reads it before the call (2026-10-28)

`docs/PRODUCT-PROPOSAL.md` is Trey's proposal for Scry beyond our friends: first principles, the vision as we understand it, the rules, the research, and a first spec with the reasoning for each piece. It answers Wes's picks 2 to 8 with recommendations and leaves the decisions to him; it supersedes `docs/VISION.md` draft 2, which stays as the record of where the conversation was. The research behind it is in `docs/research/` (box providers; pricing and Docker alternatives). Also on main as of today: the agent channel's spec amendments, build plan, lane briefs and reviews (the section below); its code is still on Forgejo and comes as a pull request.

- **Next:** Trey and Wes talk. The next draft is written from that call.
- **2026-10-29, after the call (Wes):** "We are going to do a full scale build here pretty soon. Me matt and trey are gonna get an llc and basically split everything 3 way. basically following all the ideas/rules that we had." Trey runs the build from his proposal; Wes reviews, merges and deploys. Still Wes's to decide: who holds the hosted unlock by default (proposal 5.6 reverses VISION rule 9's lean), the name, and where the agent channel sits. Decide which doc is the authority (this section says the proposal, the proposal says VISION); the next draft of either should be the single doc builders work from.
- **Name search done:** `docs/research/2026-10-29-name-search.md`. Scryproof is clear (no mark, company, app or handle). Scry alone has three live SCRY registrations, one in Class 42 SaaS, plus active unregistered software companies. Lean: Scryproof is the company and product name, Scry the nickname. Wes: "i just wanted to make sure scryproof was good."
- **Public-history secrets scan done 2026-10-29:** every commit, pushed branch and PR head. No credential, key or token ever reached history; nothing to rotate. Still in the current tree and worth scrubbing before strangers read the repo: the box IP, root user and port in `docs/HANDOFF.md`, `docs/box/if-the-pc-dies.md` and `scripts/activities/publish.sh`, next to `docs/AUDIT-2026-10-10.md` and its followup, which list the box's weak spots. Collaborator emails in commit metadata stay (a history rewrite is not worth it).
- **Repo:** public as of 2026-10-28; it was private when the sections below were written.
- **2026-11-05, Wes from the road: a work edition.** "turning this into... forking this or whatever into a different type of product for different types of users and clients. Right now its targeting gamers at some point we should probably consider a more corporate professional industry as well." Brainstorm written to `docs/VISION-WORK.md`: not a fork but a friends/work switch at install; the position "for firms that have to keep secrets, not firms that have to keep records" (rule 8 untouched, no admin read-everything, no SSO); the gap is search, pins, threads, status, file previews, push, phone layout, a plain theme and business paperwork, all already on the open list; not now, three cheap things keep the door open (the switch in the phase 5 spec, gamer-only bits as modules, the trust page written for a skeptical IT person). Four picks for Wes at the end of that file (first company, owner read-all, "sell the software" vs AGPL, where it lives); his second message added one pilot company at cost once the installer works; nothing decided, nothing in the build order.
- **2026-11-05, Wes: "We are going to rewrite it in Rust."** After "Bullshit. 3 months. I bet we could do it in a day." Spec written and parked: `docs/SPEC-rust-server.md` (server only, `server-rs/` beside `server/`, same HTTP and websocket contract, same Postgres, web/shared/desktop untouched; black-box scripts are the judge; the 24-hour bet is measured and the build continues; cutover is Wes's deploy). Not started: he said "maybe not today, but at some point." **To launch:** branch `rust-server` from `main`, one Opus lane on Phase 0 and 1 first (toolchain, local Postgres without Docker, baseline numbers, sign-in compatibility), then lanes A/B/C per the phase list; at most two lanes compiling on his PC. Fable reviews at the end of Phases 1, 5 and 10.
- **Nothing was deployed.** This push changed no code: docs only.

## Mac audio 0.5.10: built, notarized, installed on Trey's Mac; PR #11 merged to main 2026-10-27 (2026-10-26)

**Integrated and shipped to Trey's Mac 2026-10-26 ~19:00 CT.** Lane merged into `mac-0.5.8` (merge 3bb78b2), plus a plain-wording fix to the first-share permission message (the lane's version read "…Recording, If no prompt appears…" and named the dev Electron app to users). Pushed to Forgejo, then to GitHub as PR #11 on Trey's word (2026-10-26: "commit and push everything as a PR for wes and his claudes to be able to use"); Wes merged it 2026-10-27 (merge e683f81). Wes publishes `desktop/release/Mac 0.5.10 for Wes/` with `publish-mac.sh`.

- **Gate on the integrated branch:** typecheck clean, server 406/406, web 591/591, desktop 152 pass / 1 existing skip, native helper 4 scenarios, spectrum 2/2.
- **Build:** `APPLE_KEYCHAIN_PROFILE=codex-pet-sidecar-notary npm run dist:mac`: app notarization successful, DMG notarized (Accepted) and stapled. codesign strict OK; the helper `Contents/Resources/mac-audio` is Developer ID LRU27MC63Q, hardened runtime, timestamped, arm64; stapler validates app and DMG; `syspolicy_check distribution` passes; Info.plist has `NSAudioCaptureUsageDescription`; entitlements unchanged (camera, audio-input, allow-jit). Bundled client-version 1792968983494 = live client.json. `publish-mac.sh --dry-run` passes. DMG sha256 391a199c…a873, zip 936b4e48…7607, manifest baf81989…496e.
- **Signed helper in a real call:** the signed, hardened-runtime helper from the built app, dropped into the lane worktree's dev Electron, passed the full real-call check with 0 failures (window incl. WebKit, whole screen, music): `docs/checks/mac-audio-signed-helper-0.5.10.txt`. So hardened runtime and the shipped entitlements do not block Core Audio taps.
- **Installed:** `/Applications/Scryproof.app` = 0.5.10 from the DMG (0.5.9 moved to `desktop/release/mac-arm64-0.5.9-installed-aside/`); launched, signed in to scryproof.com, no crash report. Not yet exercised in the installed app: a sound share under the Scryproof identity (TCC grant is Trey's existing Screen & System Audio Recording entry for Scryproof), which is the second call's first item.
- **Wes's folder:** `desktop/release/Mac 0.5.10 for Wes/` (DMG, zip, manifest, fixed `publish-mac.sh`, READ ME FIRST with sha256s and a warning: a web-client release built without the Mac sound page code would take the sound switch away from Macs until a client with it ships).
- **Not proven:** other macOS versions (built and tested on macOS 27.0.1 only), output-device changes during a share (the helper's clock is the default output device at share start; switching to AirPods mid-share is untested), and Activities sound (by design video-only on a Mac).

**The lane's own record follows.** See `docs/SPEC-mac-audio.md` for the route, path inventory, review dispositions, exact commands and output. Swift Core Audio taps feed the existing PCM/LiveKit E2EE bridge for Mac window sound, whole-screen sound and music. Desktop is 0.5.10, with helper packaging/signing inputs and capability guards for macOS 14.2+.

- **R1:** process ownership includes responsible PID, capturing launchd-parented WebKit XPC audio while call exclusion wins. A separate WKWebView app's tone reached alex; another program/call/mic stayed out.
- **R2:** partial writes are completed; EAGAIN drops only whole pending chunks under a 0.5-second application queue cap. A real pipe reader paused for one second and then received fresh PCM. Four native scenarios and nine mutation red proofs passed.
- **R3:** the permission message now says Cmd-Q and explains that closing hides the app. The first share showed that instruction without Invalid capture constraints; after a real quit/reopen the old error was absent. No Screen Recording prompt appeared on this Mac, so Trey added dev Electron manually using + in Settings. The message includes that fallback.
- **R4:** picker/Activities/mixer/connection text is Mac-appropriate; the live check asserts "this Mac".
- **R5:** Electron's combined Screen & System Audio Recording grant yielded 61,440 PCM bytes / 15,892 nonzero bytes, with no separate audio-only prompt. The coordinator declined an extra toggle-off denial test. No actual denied-buffer behavior is claimed. The installed Scryproof app/grants were untouched.

The real call uses wes in LaunchServices-launched Electron and alex in headless Chromium, local LiveKit 1.13.6 and real sender-key agreement. A=1000 Hz (WebKit), B=1500 Hz, mic=440 Hz, final call tone=2500 Hz; output volume 0.3. A separate native include tap proves the call actually plays above -45 dBFS. Window, screen and music must exclude call/mic by 25 dB. The passing before-red run is in `docs/checks/mac-audio-before-red.txt`; the red proof in `docs/checks/mac-audio-red.txt` deliberately admitted the call at -35.3 dB against programs around -44.9 dB, while its -20.8 dBFS playback control passed. Two primary call assertions failed as required (plus two then-active supplemental assertions).

The coordinator approved 2500 Hz after the 700 Hz search's 750 Hz neighbour picked up program/codec side noise: ON/OFF stayed within 1 dB and independent native taps rejected the call. He later ruled that ON/OFF stays pass/fail in the controlled window mix and diagnostic-only in whole-screen/music, where unrelated audio changes between time windows. The intermittent music ON -108.8 / OFF -129.0 / floor -130.4 dB and extra 609/797/844 Hz peaks are retained in `docs/checks/mac-audio-restored.txt`; the primary 25 dB check passed. This history is not silently tuned away. Final output is `docs/checks/mac-audio-call.txt`: **0 failures** under the final rule. A final cleanup-only fix stops the unpublished capture track if native music startup throws; its targeted test was observed red before the fix and green afterwards.

Checks: desktop **152 passed / 1 existing notarized-release skip**, targeted web **84 passed**, native **4 scenarios / 11 assertions**, spectrum **2 passed**, root typecheck, web build and clean arm64 helper compilation. New native/spectrum/permission-wording tests were red-proofed. No full gate or signed/notarized build was run. All lane-started services/apps/helpers are stopped before commit.

![Mac window sound picker](shots/mac-audio-picker-window.png)
![Mac screen sound and connection panel](shots/mac-audio-connection-screen.png)
![Mac music sharing](shots/mac-audio-connection-music.png)

For another live check, keep the display awake with `caffeinate -dimsu -- ...` and launch dev Electron through LaunchServices (the script does this), so TCC names Electron rather than cmux. Dev Electron (`com.github.Electron`) is allowed now; do not reset installed Scryproof or cmux grants. The worktree-local `.mac-audio-check/livekit-server` is native 1.13.6; the supplied `.tools` symlink is Linux-only. The checker discovers installed Playwright Chromium; the Google Chrome.app wrapper points to a missing cache version.

Activities inside Scryproof remain video-only on Mac because their sound shares the call's Chromium audio process. A separate game/app is the supported sound source. (Parent steps done; see the top of this section. Remaining: the Trey/Wes call.) Wes publishes installer/zip/manifest; web changes stay bundled-only until his web-client release. Other macOS versions, device changes during capture and the signed installed-runtime lane remain unproven.

## Agent channel: built, reviewed, accepted; Trey's first look done and his calls confirmed; not deployed (2026-10-27, Trey's side)

Members' AI coding agents (vanilla Claude Code, Loom; Codex later) join one flagged text channel as participants, with their owner's permissions as a ceiling. Spec `docs/agent-channel-spec.md` (draft 3, amended 2026-10-26 and 2026-10-27). Epic bead `Scryproof-bbf`. First release is spec phases 1–3 only (Trey 2026-10-26); phases 4–7 are deferred (`Scryproof-bbf.2`). The code is on branch `agent-channel` on Forgejo only, not on GitHub or the box; its documents (the spec, `docs/plans/2026-10-26-agent-channel-build.md`, `docs/briefs/agent-channel/`, `docs/reviews/agent-channel/`) are on main as of 2026-10-28 so Wes's agents can read what was built before the pull request lands.

**What is built** (relaunched 2026-10-27 04:00 CT on Loom; GPT Terra and Sol, Claude Opus and Sonnet lanes; plan `docs/plans/2026-10-26-agent-channel-build.md`):

- **Agent accounts and the wall.** Settings → My agents: create an agent (username `owner.slug`), see its token once, regenerate or delete it, choose its wake mode, enroll it in your servers. A moderator flags a text channel "Agents can read and post here" (refused while the channel is encrypted, and encryption is refused while agents are allowed). An agent's permissions never exceed its owner's, computed on the server in every permission path; agent tokens work only on `/api/agent/*` and human cookies never do. Leaving, kick, ban and host removal take the owner's agents with them.
- **Markdown that agents write**: fenced code (no highlighter), headings, lists, tables, quotes, for every message, through the app's own tokenizer, never HTML. A mention inside code neither renders nor pings.
- **The stream and wake engine**: one live stream per agent; the first qualifying message after quiet is pushed at once, the next 3 s are batched; modes all / mentions / off, live and on catch-up; the loop breaker pauses agents after six agent messages in a row until a person posts; token regeneration, deletion or removal closes the stream at once.
- **The connector, `scry`** (`connector/`, run on each member's own machine): `scry connect --server URL` (token at a hidden prompt or on stdin, never an argument), `read`, `send`, `wait` (what Loom uses as a background job), `doctor`, `schema`, and `scry serve claude`, a hand-written Claude Code channel server.
- **Agent presence and the guide**: an Agents group in the member list (connector online/offline, wake mode), a robot badge on agent posts, an "is thinking…" line, a pause banner, and the in-app "Your agent" guide (ten sections, Claude Code and Loom recipes).

**How it was checked.** Every slice was reviewed by Grok (`docs/reviews/agent-channel/`), fixed, given a few high-value tests chosen by a test audit (Trey's rule for this build: build lanes write no tests), and accepted by a model family other than its builder, with live walks and captures: markdown `docs/shots/agent-markdown/acceptance/`, wake `docs/shots/agent-wake/acceptance-walk.txt`, accounts `docs/shots/agent-accounts/acceptance/`, presence and guide `docs/shots/agent-ui/acceptance/` (including two real Loom rounds following the guide), connector `docs/shots/agent-connector/acceptance/README.md`. Integrated gate green at `527041f`, the final code including the speed fix (and before it at `ba42c61`): typecheck clean, server 461/461, web 600/600, desktop 152 pass / 1 existing skip, connector 22/22, build, `test:prod` 15/15 (including a wake through the proxy), smoke 104/104.

**Performance** (`docs/shots/agent-perf/baseline.md`): a mention wakes an agent in about 20 ms (median over 50; 95th percentile 25–33 ms) against the spec's one second. Rendering is fast on a laptop; on a slowed phone-sized window a long markdown channel froze briefly on each new message, and memoising message bodies made that 24% faster (kept; a cross-family review caught that the first version left names you set on your own device stale inside @mentions, fixed and checked live). The next gains are listed there.

**Trey's first look, 2026-10-27 (on the tailnet first-look copy):**

- He asked, in the test channel, for an agent channel to be obvious at a glance inside the channel and in the channel list. Done: the robot takes the #'s place wherever a channel's mark shows, and the agents line under the header is tinted (shots `shots/agent-ui/first-look/`).
- Found while checking it: a mention of an agent read "@Claude" while its posts say "Mara's Claude". Mentions, reply lines and reaction lists now use the owner-prefixed name.
- **Claude Code walk passed live.** Trey's own signed-in Claude Code (his `ccp` launcher, in a herdr tab driven by the coordinating session at his direction) was woken by a mention and replied, threaded, robot badge; exiting released the wake lock and the member list showed it offline. Trey: "this is great and working". `ccp` passes `--strict-mcp-config`, so it needs `--mcp-config <folder>/.mcp.json`. Evidence: `shots/agent-connector/acceptance/README.md`, "Live Claude Code walk".
- **Ruling, Trey 2026-10-27: "yes, full markdown support." Done, merged 7ab2c3f.** Masked links show their site, images are links (never fetched), rules, task lists, lists nested to 8 levels, h4–h6, prose-only underscores, escapes, any-length code spans and fences. One Opus review (spaced spoilers had leaked, mentions could be swallowed, a quadratic case) and one fix round; all fixed. Coordinator calls, confirmed by Trey below: link text holding a mention or spoiler is not a link; URLs with a username are never links. bd memory `trey-ruling-2026-10-27-full-markdown`. Also hid the encryption control in agent channels and stopped the guide command wrapping on phones. Evidence and gate: `shots/agent-markdown/full-markdown/README.md`.

- **Ruling, Trey 2026-10-27 ~16:05 CT: "yes, i'm fine w/ all of your calls"** (bd memory `trey-ruling-2026-10-27-agent-calls`). Confirmed: a kicked agent can be re-added by its owner only after someone makes a new invite to that server (the rule people already follow); `scry connect` reads the token from a hidden prompt or stdin and `--token` is gone (Grok showed the token visible in the process list); a deleted agent's username stays reserved; spec 6.5's per-behaviour regression tests and `scry schema` snapshot were replaced by Trey's test rule (each behaviour checked live at acceptance); and the markdown calls above (plus `[@everyone](url)` pings like `@everyone`).
- **No deploy yet** (Trey, same message; bd memory `trey-ruling-2026-10-27-no-deploy-yet`). Where members get the connector is deferred to the next session; the guide still says "a copy of the Scryproof repo".

**Pick up here (next session):**

1. Where members get the `scry` connector (Trey wants to talk it through first).
2. Trey's own dogfood (`Scryproof-xzi`): his Claude Code is proven live; the Loom half and every wake mode with two of his agents are his to try.
3. The gated ship to the box (`Scryproof-ja2`), where real nginx with TLS and Postgres get their first run. Needs Trey's word for GitHub and Wes's release.

**Fixed since first noticed:** the encryption toggle no longer shows in agent channels, and the guide's Claude dev-channels command no longer wraps mid-word on a phone (both in the full-markdown merge).

**Known limits:** no real nginx on the Mac (`test:prod` rehearses the template; the box run is the proof); people's usernames may contain dots, so an agent username can clash with a person's, and creation then refuses with a plain message. Dependency advisories that predate this branch (zod, fastify, fast-uri; dev-only shell-quote via concurrently) have their own bead.


The screenshots, acceptance walks and performance baseline this section names live under `docs/shots/` on the `agent-channel` branch and arrive with the code pull request.

## Mac app from main: 0.5.9 verified and call-tested; sound on the Mac being built for 0.5.10 (2026-10-26, Trey's side)

Trey 2026-10-26: "let's get a macos update done and working and published". Wes found 2026-10-23 that no Mac build was ever on the box (the Mac button on /download 404s), and the 10-19 Mac build predates his pop-out crash fix.

- **Built** from GitHub main d92c535 (live client 1792968983494, pop-out fix included) with `APPLE_KEYCHAIN_PROFILE=codex-pet-sidecar-notary npm run dist:mac` (root `node_modules` was missing; `npm ci` first). App and DMG notarized, DMG stapled. zip sha256 33314dc7…, DMG d11162da…, manifest 6ae2ab3a…. codesign strict OK, `syspolicy_check distribution` passes, entitlements only allow-jit, audio-input, camera; `publish-mac.sh --dry-run` passes; desktop unit tests 150 pass / 1 skipped on the Mac. The bundle carries the pop-out fix and client-version 1792968983494 (same as the box).
- **On Trey's Mac:** installed from the DMG (the 10-19 build is set aside at `desktop/release/mac-arm64-0.5.9-oct19-aside/`), launched signed in to the live server, no crash report. ![Mac 0.5.9 on Trey's Mac](shots/mac-0.5.9-trey-mac.png)
- **On a clean Mac:** stock macOS 26.6.2 in a Tart VM, Gatekeeper at "App Store & Known Developers". Controls first: an ad-hoc signed quarantined app is rejected, Tart (notarized) is accepted. The DMG marked as downloaded by Safari, dragged to Applications, gives the normal "downloaded from the Internet… Apple checked it for malicious software and none was detected" prompt; Open reaches the sign-in screen. Running straight from the DMG also opens. VM deleted afterwards at Trey's word. Next time: the Cirrus vanilla image ships with Gatekeeper off, and `spctl --global-enable` turns on App-Store-only, which rejects every Developer ID app; on macOS 15+ "Known Developers" can only be set in System Settings. ![First open on a clean Mac](shots/mac-0.5.9-clean-mac-first-open.png) ![Sign-in on a clean Mac](shots/mac-0.5.9-clean-mac-signin.png)
- **Found and fixed:** `scripts/publish-mac.sh` called `shasum`, which Git Bash on Windows does not have, so Wes's run would have stopped before uploading. Now it uses `sha256sum` when present. Red-proofed with `shasum` hidden; not run on Windows. Branch `mac-publish-from-windows` (one commit on GitHub main d92c535), merged into `mac-0.5.8`. Not on GitHub.
- **Ready to hand to Wes:** `desktop/release/Mac 0.5.9 for Wes/` (gitignored): the three release files, the fixed script, and a note with the steps and checksums.
- **Call test 2026-10-26 ~16:40 CT, Trey on this build with Wes (Trey: "tested basically everything else you listed all worked"):** voice, camera, screen share, pop-out close (no crash), watch from a name, push-to-talk. Wes shared his screen with sound from Windows: "echo bug is fixed all worked perfectly".
- **Found in the call:** (a) after the first macOS Screen Recording prompt, the app showed "The screen share could not be started: Invalid capture constraints", and the message was still on screen after a restart; (b) a Mac cannot share sound at all (Windows-only by design so far).
- **Trey 2026-10-26: build sound on the Mac before publishing** ("share audio w/ stream, do the music stream thing, all audio stuff that doesn't currently work on mac, should"; "lmk when it's fully 100% ready for me and wes to sit down and do this again"). Brief: `docs/briefs/mac-audio.md` (one Sol worker at high effort; the parent reviews, rebuilds as 0.5.10, notarizes, reinstalls on Trey's Mac). Publishing, the GitHub PR and the hand-over folder wait for that build and a second call test. The folder above holds 0.5.9 and will be rebuilt.
- **After the second call test and publish:** the three served files' hashes, the /download Mac button, and the kept 0.5.5 app at `desktop/release/mac-arm64-0.5.5-kept/` updating itself, the first real Mac self-update.
- **Not proven:** 0.5.9's own updater code runs live only at the next Mac release (step 3 exercises 0.5.5's).

## Pick up here (2026-10-26, night)

**LIVE 2026-10-26 ~22:00 ET: Mac app 0.5.10 on scryproof.com/download (Wes: "go ahead and deploy").** Trey's PR #11 (`mac-sound-0.5.10`) merged into main at e683f81: Mac sound sharing via a Swift Core Audio helper (`desktop/mac-audio/`, macOS 14.2+), the screen-share permission fix, `publish-mac.sh` fixed for Git Bash, agent-channel spec (`docs/agent-channel-spec.md`, no code). Checked here: typecheck clean, web 591, server 406, desktop 103 pass + 50 Mac-only skips. The three files came from the draft GitHub release `mac-0.5.10` (left as a draft) into `desktop/release/`, then `bash scripts/publish-mac.sh`. DMG sha256 391a199c78349b26852b7f41fe1e4ebd508e58ce4cabfd71460f9d6e8a3fa873, zip 936b4e480cee075e812ea54882b707088cdda2cd6033ef6efa029b9fee7a7607, update key 192949c7c5d08dfe02c782d9d80fe4da52493442664808eb17b5d59be9c708ae. **LIVE 2026-10-27 ~00:31 ET (Wes: "you can do everything now"): web client 1793075353393** built from this main, changelog entry `2026-10-27-mac-sound-share`. **Not done:** the GitHub release notes with the hashes (public post, his call; the `mac-0.5.10` draft release is still a draft).

## Earlier pick-up (2026-10-23, afternoon)

**Built, not shipped (Wes, 2026-10-23: "when you share something, for the person sharing their screen, they don't have to see the stream").** `VoicePanel.tsx`: your own screen share renders as a card ("Sharing your screen", Show me link) instead of the live picture; the live tile gets a Hide button that also drops focus if it was big. State is `peekOwn`, local to the panel, off by default; `asCard()` decides, `focusKeyOf` uses it so a hidden own share cannot be big. Other people's tiles untouched. Comments-on-your-screen list unchanged. Typecheck clean, stream-watch tests 13/13. No screenshot: the share harnesses run on the Linux devbox. Changelog `2026-10-23-own-share-hidden`. To ship: `scripts/release.sh` on Wes's yes.

**Mac (Wes, 2026-10-23: "I thought we planned to have you plan to build for both versions" then "we leave that for trey or matt").** Fact found today: no Mac installer has ever been on the box (`downloads/` has only installer.json), so the Mac button on /download 404s for every Mac user. Trey's notarized 0.5.9 (10-19) never reached this PC. Fix when Trey or Matt pick it up: (1) send the three files, `publish-mac.sh` here on Wes's yes; (2) a GitHub Actions Mac runner that builds and notarizes from main (Trey's cert + notary login as repo secrets).

**eMudhra/emSign CA compromise (Cortland's note, 2026-10-23):** does not touch us. Our cert is Let's Encrypt; the box's ca-certificates is already the USN-8944-1 fix; browsers block the keys. Loose end: the box's Node 24.19.0 carries its own root list with the old root, affects only outbound fetches (YouTube card, web push); bump Node when a release removes it.

## Earlier pick-up (2026-10-22, morning)

**Closed by Wes, 2026-10-22:** Lady of the Lake theme (drop it, "we don't care about that"); ask-for-a-server works ("tested it with someone"); the screen-share audio leak ("I think the audio share is now fixed"); Discord question answered. Mac: Wes wants every desktop change built "with intentions of updating it for both windows and Mac", Trey testing and publishing the Mac side. A Mac build cannot be made on this PC (signing and notarising need macOS), so the rule is: desktop version bumps and `main` stay Mac-ready, Trey runs `npm run dist:mac` from `main` and sends the three files, `scripts/publish-mac.sh` runs here on Wes's yes.

**SHIPPED in client 1792694708005 (Wes, 2026-10-22: "make queenies work like the real version where once you add a queen it auto blocks the direct lines" and "Let people add pics or gifs for server icons"):**
1. **Queenies auto-cross.** `Queens.tsx`: a placed queen's row, column, colour region and eight neighbours show as crosses (derived from the queens each render, `covered`, not stored; lighter style `.qn-cross.auto`). Tapping an auto-crossed empty square goes straight to a queen. `stuck()` sees the derived crosses. Help text in `GameHead.tsx` updated. Shot: `docs/shots/queens-auto-cross.png`.
2. **Server pictures.** Table `server_icons` (migration 0036), routes in `server/src/routes/server-icon.ts`: `POST/DELETE /api/servers/:id/icon` (MANAGE_SERVER, 2 MB, png/jpeg/webp/gif), `GET /api/server-icons/:serverId/:iconId` (members only, cached a week, address changes per picture, old one deleted). `PATCH /api/servers/:id` no longer accepts `iconUrl` (an outside URL would be a third party in the data path). Web: Overview pane of server settings has the picker; stills go through `scrubImage` + `squareOff` (now `web/src/lib/square-off.ts`, shared with avatars), GIFs are sent as they are so they keep moving (no EXIF in GIF). Rail shows `<img class="rail-icon">` in place of the letters. Tests: `server-icon.test.ts`, and a hidden-from-outsiders case in `route-authorization.test.ts`. Shots: `docs/shots/server-icon.png`, `server-icon-rail.png`.
3. **Song request queue on streams (Wes, 2026-10-22, on "comment or que section": "Meant like a song request queue").** Same sealed packet as a comment with an optional `kind`: `request` (goes in the comments with a REQUEST tag and in the stream's queue) or `played` (text is the request key; only the stream's sharer may send one, checked on both ends with `sharerOf(sid)`). `StreamComments` keeps a `queue` per stream; snapshot has `queues`. `StreamChat.tsx`: a note (&#9834;) toggle beside the box, a "Song requests" list above the comments, "Played" buttons for the sharer. Memory only, gone with the stream. Test at the end of `stream-chat.test.ts`. Checked live: `scripts/stream-chat-check.mjs 2` (request, non-sharer refused, played empties the queue) and `3` with `CHAT_SHOTS=docs/shots` (shots `stream-chat-sharer.png`, `stream-chat-screen.png`); both need `npm run dev:livekit` running.
Changelog: all three are notes on `2026-10-22-profile-card-message` (title "Server pictures, Queens crosses off for you"). To ship: `scripts/release.sh` on Wes's yes. Dev API note: `tsx watch` did not pick up the new route/migration; it had to be killed and started again (PAPERCUTS 2026-10-22).

**LIVE 2026-10-22 ~14:47 ET:** client 1792694708005 (server pictures + migration 0036, Queenies auto-cross, song requests). Earlier today: 1792674470768 (profile-card message fix).

## Earlier pick-up (2026-10-20, evening)

**LIVE as of 2026-10-21 ~06:35 ET (Wes, 02:3x: "Fix whatever and deploy whatever. going to bed. just do it").** Client 1792578641976 on scryproof.com; Windows installer 0.5.9 at /download (sha256 4561062de0095b697692f644f627c93d49b39fdc720cc3fd8d5aba15c587a781, update key sha256 755f8ba552e2d4aadd36c6a46fdeb085c12abf71f5818df322d65e07ae8ae35a). Not done: GitHub release notes with the hashes (public post, his call), and Mac 0.5.9 (Trey must rebuild from main after the pop-out fix, then `publish-mac.sh`).

**What shipped (Wes, 2026-10-20: three asks, merged and built):**
1. **Trey's PR 10 (`mac-0.5.9`) merged into main, commit 6326b15.** Both sides had built the audit's recovery update key and the game-microphone consent. Kept Trey's `trustedKeys`/`permissionDecision` shape (his Mac updater calls it), kept main's streamed download (`saveCapped`) and `crash-core` reload, made a bad baked key skip instead of throw (main's test). Desktop 101 pass, web 581, server 403, typecheck clean. Shared win for Windows: the missing-mic fallback (`voice-prefs.ts`, `voice-session.ts`). Desktop version is now 0.5.9. Trey's `STATE.md` and `.beads/` came along; drop them if Wes minds. Not run inside Electron on Windows from this tree yet.
2. **Ask for a server (Wes: "open up the availability for other people to make servers but... I hit a button that approves it just so they don't go crazy with it").** Everyone sees the + on the rail; a non-host's Create becomes a request (`server_requests` table, migration 0035, one row per person, asking again renames it). Wes gets a `server_request` gateway event and a `?` rail button with a count; `ready` carries the waiting list so it survives reload. Approve makes the server owned by the asker and it appears on their rail like their own creation. Routes: `POST /api/servers` (non-host returns `{request}`), `GET/POST /api/host/server-requests[/:id]`. Test in `server-create.test.ts`. Shots: `docs/shots/server-ask.png`, `docs/shots/server-approve.png`. Skipped: a phone push to Wes (push is tied to messages), and telling the asker when it's a no (the request just goes away).
3. **Tip jar (Wes: "add my Venmo me / tip thing at the top of basically every server").** A `$` in every server's sidebar header opens a Tip Wes dialog with his Venmo QR (`web/public/venmo-islandwes.png`, cropped from his phone screenshot) linking to venmo.com/u/islandwes. Shot: `docs/shots/tip-wes.png`.
4. **Pop-out crash fixed (Wes, 2026-10-21 02:27, on installed 0.5.8: "popped out stream and this happened" + an Electron "JavaScript error in the main process / Object has been destroyed" box).** `main.js` `did-create-window` read `child.webContents` inside the child's `closed` handler, after the window was destroyed. Now holds the contents in a local. 0.5.9 installer rebuilt with it. Trey's Mac 0.5.9 files were built before this fix: he needs to rebuild from main (commit after 02a3f4f) before `publish-mac.sh`.
Changelog entry `2026-10-21-ask-for-a-server` is in. To ship: `scripts/release.sh` for the client, then Windows 0.5.9 build (`npm run dist` in `desktop`) and Trey's Mac files via `scripts/publish-mac.sh` from this PC, each on its own yes.

## Earlier pick-up (2026-10-20, early)

**LIVE 2026-10-19 23:58 ET (client 1792468584122; Wes: "yea go for it"): stream comments start closed. Wes on the first screenshot: "the comments thing is kinda in the way honestly"; he picked "start hidden or make it easy to hide". A Comments button at the top right of a watched screen opens the column, counts new ones while closed, and the choice holds for the rest of the tab (`columnWanted` in `StreamChat.tsx`). The check (`scripts/stream-chat-check.mjs 3`) now expects the closed start; shot `docs/shots/stream-chat-closed.png`. Wes also asked whether the speaking indicator still exists: yes, the ring on tiles and the sidebar plus the Mixer meters; alone in a call nobody else lights up.**

**LIVE 2026-10-19 23:34 ET (client 1792467166358, commit e9a52e9; Wes: "yes go ahead and deploy"): share-sound labels and the window-share path, YouTube cards, in-app video, stream comments. Proven live: health ok, the box serves client 1792467166358, the link-preview route answers (401 signed out), the served bundle carries all three What's new entries. Not proven: nobody has used any of it signed in on the live site; the box's outbound fetch to YouTube (first real card on the live site will show). The first release run stopped at the gate: a changelog id must start with its date (fixed, `2026-10-19-app-sound`).** **LIVE 2026-10-19 23:40 ET (Wes: "yup"): desktop installer 0.5.8 published to /download (sha256 2b01b040da0f4fca03fd4c923e4553a8d4a917b2c700e65fd404813c4942f580, update key 755f8ba552e2d4aadd36c6a46fdeb085c12abf71f5818df322d65e07ae8ae35a), with its matching client 1792467348840 released right after (the box serves it, health ok). Installed apps offer 0.5.8 within the hour. Not proven: nobody has installed 0.5.8 yet; the game-mic dialog, the crash reload and the recovery key path have only been unit-tested, never run inside Electron. Wes may paste the two hashes into the GitHub release notes by hand.** Wes 10-19: "run final tests needed for the screenshare bug. Then lets figure out a way to show like a thumbnail or something of a youtube vid in the app. Also maybe we add like a video player as well so they don't have to download videos that are uploaded." Then, offered the backlog: stream chat and the 0.5.8 desktop items ("all is fine" = build, not deploy).

- **Stream comments (Wes 10-06: "a comment or que section where people watching/listening to a stream can post temp comments").** Built by an Opus agent from `docs/SPEC-stream-chat.md` (its summary, decisions and open problems are at the top of that file). Comments sit beside a watched screen, in a popped-out window, under a music source in the mixer and on the sharer's own cards; memory only, gone when the stream ends; "Encrypted" shown under the call's own condition. **Finding that changed the design:** livekit-client 2.22.3 encrypts data messages in transit but reports every received packet as `encryptionType` NONE (its sender never fills the field), so a receiver cannot tell a sealed packet from one the media server made up. So each comment is sealed by us: AES-GCM under HKDF(sender's media key, salt = call id, info "scryproof stream chat v1"), additional data [call id, sender, epoch]; the receiver opens it under the key of whoever LiveKit says sent it and drops anything else. Same finding, for later: Matt's music-listener presence packets are encrypted in transit (the older HANDOFF line calling them "not end-to-end encrypted" is too pessimistic) but the receiver also accepts a plain packet, so the server could fake who is listening; not changed. Code: `web/src/lib/stream-chat.ts`, the "stream comments" block in `voice-session.ts`, `web/src/components/StreamChat.tsx`, `PopOut.tsx`. Checks: `scripts/stream-chat-check.mjs 0|2|3|4` (three headless browsers; wrong key drops it, a plain packet shows to nobody, pop-out carries comments both ways, stop empties every strip), 57 steps pass; unit tests in `web/src/tests/stream-chat.test.ts`. Shots `docs/shots/stream-chat-{screen,sharer,mobile,popout,music,music-sharer}.png`. Open: "que" may have meant a song-request queue (ask Wes); moderation is client-only (server-side would be `canPublishData: false`, which also silences music presence); no history for late joiners; a comment that lands during a key change is lost; not yet tried between two real PCs or in the desktop app's pop-out.
- **Desktop 0.5.8 hardening (audit findings 15, 26, plus two low items), by an Opus agent, reviewed:** the Activities game frame no longer gets the mic silently: a system dialog "The game wants your microphone. Sound sent to a game is not end-to-end encrypted." once per app run (`permissions-core.js`); a second, offline recovery signing key is baked in so a client or Windows installer signed by either key verifies (`update-core.js signedByAny`, `installer-core.js`; the Mac manifest still checks Trey's single key). **The recovery private half is only at `C:\Users\weshu\.scryproof\update-key-recovery.pem`; Wes should copy it off this PC.** `make-update.mjs` no longer rewrites the baked public key on every run (it would have clobbered it when signing with the recovery key). Client and installer downloads stream to disk and stop at the signed size or 512 MB (`saveCapped`; the installer manifest allows 400 MB, so 256 would have refused a legitimate installer). A renderer crash reloads the window once; a second within a minute says "Scryproof stopped. Open it again." and quits; a clean exit is ignored (`crash-core.js`). Desktop tests 102 pass, 47 Mac skips. Nothing run inside Electron (a dev launch would contact scryproof.com); `main.js` syntax-checked only.
- **Proven in real browsers tonight (`scripts/sealed-video-check.mjs`):** a video sent in an encrypted channel shows "Play clip.mp4" to the reader, unlocks on press and plays (the server holds only sealed.bin); a YouTube link in a DM waits for Show preview, then draws the card and thumbnail from the box. A fresh encrypted channel refuses to send until the writer has let another device in, so that check runs two devices.
- **Earlier the same night (2026-10-19):**

- **Share-sound check, 2026-10-19 ~22:15 ET, quiet run:** all 36 steps pass (window share: shared program +51 dB, other program and both mics at the floor; whole screen: both programs in, alex's voice and wes's mic 20 dB or more below them; helper gone after Stop). Suites: typecheck clean, server 398, web 573 (two new), desktop 89 pass 47 Mac skips. Nothing changed on the share path since 10-14; this is the pre-release gate, run once more.
- **Still the open question on the leak:** the desktop path is clean on this PC. The friend who heard the call in their own stream (mute screen sound removed it, Wes 10-14) was on some other path: Chrome in a browser, Windows older than 10 2004, or an old app. Next time it happens: app or browser, and a screenshot of their connection panel while sharing.
- **YouTube card (`server/src/routes/link-preview.ts`, `web/src/components/YouTubeCard.tsx`, `web/src/lib/youtube.ts`):** the first YouTube link in a message (watch, youtu.be, shorts, embed, live; not inside a spoiler) gets a card under it: thumbnail, title, author, opens YouTube in a new tab. The box fetches oEmbed and hqdefault.jpg once, caches 24 h in memory, serves the thumbnail itself as a sandboxed JPEG. Members never talk to Google (rule 1: the box makes one outbound request per video id; no Google script or iframe in the page, so no embedded player). In encrypted channels and DMs the card is click-to-load ("Show preview"), so a sealed message's link is not reported to the server unasked. 60 lookups a minute a person. Test: `server/src/tests/link-preview.test.ts` (upstream stubbed), `web/src/tests/youtube.test.ts`.
- **Video player:** unsealed mp4/webm uploads play in place (`<video controls>`; the server already served those two types inline). Sealed files in encrypted channels and DMs show "Play name" and unlock into memory on press, then play. Shot `docs/shots/youtube-card-and-video.png` (dev box, real YouTube fetch, 4 s ffmpeg clip).
- **Not proven:** the sealed-channel Play path and the DM card were typechecked, not clicked; the box's outbound HTTPS to youtube.com and i.ytimg.com (the firewall allows web-push out, so it should); what the card looks like on a phone.
- **Waiting on Wes, each its own yes:** (1) desktop installer 0.5.8: build, sign, publish (now also carries the hardening above). (2) client/server release with `scripts/release.sh` (changelog entries `2026-10-19-stream-comments`, `2026-10-19-youtube-and-video` and `2026-10-19-app-sound`; redate on the day). Suites before the push: typecheck clean, server 403, web 579, desktop 102.

## Previous pick-up (2026-10-14, early)

**THE CALL LEAK DOES NOT REPRODUCE ON THE DESKTOP PATH, EVEN LOUD. The share-sound check passes clean; the installer and release are still waiting on Wes.** Wes 10-14: "run the tests that you need to do for the screenshare stuff". That was step (1) of the 10-12 block: run the check with the app at a real volume and look for the call in a whole-screen share.

- **Loud run (`SHARE_CHECK_VOLUME=0.3 node scripts/share-sound-check.mjs`, new knob):** wes's app really played alex's 700 Hz voice to the PC at -19.9 dBFS (app-sound.exe on its own window; the quiet runs had it at -69). The whole-screen share alex received carried both tone programs at +54 dB and alex's voice at -137 dB, i.e. absent, same as the quiet runs. **In a real encrypted call on this PC, a whole-screen share with sound leaves the call out, loud or quiet.** Three quiet runs the same morning agree (floors -134 to -138 dB, so the PC was quiet this time).
- **Why that matters for what Wes hears:** the live installer is 0.5.7 and the live client is from 10-10. Both already have this exact whole-screen path (Electron 44.4.3 since the first desktop build on 09-21; `audio: 'loopback'` in the shell plus `restrictOwnAudio` in the page since 10-04). So "the call is in everyone's shares" is not explained by the desktop's whole-screen or window share. What 0.5.7 does leak is other programs (a window share with sound is whole-PC loopback until 0.5.8 ships), which matches "could hear a game in the background" but not "I could hear myself in the stream".
- **ANSWERED BY WES 10-14: "when i was watching the movie, i did do mute screen sound and it went away." So the call was in that friend's stream, not in their mic.** The desktop path on this PC is proven clean, so that friend was on a different path: Chrome in a browser (untested here), Windows older than 10 2004 (no process exclusion, falls back to whole-PC loopback), or an old app version. Next: find out app or browser, and get a screenshot of their connection panel while sharing (it already says "call left out" or "call in"). Then build for that path.
- **Earlier candidates, for the record:** (a) friends sharing from a plain Chrome browser: `docs/spikes/app-sound/chrome-restrict/probe.mjs` could not get Chrome to share real system audio without a human on its picker (notes in the spike README and PAPERCUTS). (b) The acoustic path: a friend on speakers, Wes's voice out the speakers into the friend's mic, coming back in the friend's voice track, not the stream. The brother on a headset has no leak, which fits (b) and does not fit a loopback leak (loopback does not care about headsets). One-minute test Wes can do with a friend next time he hears himself: press "Mute screen sound" on the friend's stream. Echo gone means it is in the stream; echo stays means it is the friend's mic, and the fix is their echo cancellation or a headset.
- **Check fixed:** the H "call is not in it" checks compared a suspect pitch against the floor, and with a floor at digital silence (-138 dB) 12 dB of analyser noise at 440 Hz failed it. Now a pitch counts as absent when it is 20 dB or more below the tone programs (which are 300 to 1000 times quieter than the voices). H also prints the eight loudest pitches. Clean run 2026-10-14 ~04:47 ET, shots refreshed in `docs/shots/share-sound-*.png`.
- **Not proven:** a real friend on another PC; Wes's ears; anything on the live box.
- **Waiting on Wes, each its own yes:** (1) desktop installer 0.5.8 (window shares send one program's sound; helper exe in the installer): build, sign, publish. (2) client/server release with `scripts/release.sh` (changelog entry `2026-10-19-app-sound`, redate on the day). Shipping 0.5.8 fixes the "game in the background" half for sure; the "hear myself" half needs the mute test above first.
- **Next if the mute test says "in the stream":** build the instrument into the app: while sharing with sound, compare the share's audio against what the app is playing and show "call in your share: yes/no" in the connection panel. Then stop relying on Windows' exclusion for whole-screen shares (ask which program's sound to send, use the helper), as planned on 10-13.

## Previous pick-up (2026-10-12, morning)

**BUILT AND PROVEN LOCALLY, NOT RELEASED: one app's sound when sharing, watch from the name pop-up, pop-out windows, 100 sounds.** Wes's asks (his words): "click on their name in the voice channel... option to watch their stream from that pop up"; "Only 24 soundboard options. Rookie numbers!!!"; "streams can be popped out, so i can watch on separate screens"; "watch more than one stream at a time"; and the serious one: sharing Spotify with sound, friends "could hear a game in the background"; watching a friend's movie share "if I said something I could hear it in the stream". Commits 55c0e51, b0edeb7 and the one after this note.

- **How app sound works:** `desktop/app-sound/AppSound.cs` (built by `desktop/scripts/build-app-sound.mjs` with the .NET Framework csc, shipped as `app-sound.exe` in the installer) records one window's process tree with Windows process loopback and streams PCM to the page, which publishes it as the share's sound. Whole-screen shares use `loopbackWithoutChrome` (the app's own sound, i.e. the call, left out). Windows 10 2004+ only; older falls back to whole PC. A Chrome window sends all of Chrome's sound. Mac unchanged. Probes and numbers: `docs/spikes/app-sound/README.md`; design notes in `docs/SPEC-app-audio.md`.
- **Proven by `node scripts/share-sound-check.mjs`** (real desktop app as wes, headless Chrome as alex, local LiveKit, encrypted; needs `npm run dev:livekit`, `npm run dev`, seed, web build; tone programs at gain 0.0003, silent): alex hears the shared window 51 dB above the floor; the other program, wes's mic and alex's own mic all at the floor (under 1 dB); panel says "Share sound this window only"; card Watch stream plays; pop-out shows new frames and closes with Stop watching; helper gone 0.8 s after Stop sharing. All pass. Shots `docs/shots/share-sound-{picker,stage,popout}.png`.
- **Found and fixed by that check:** Stop watching then Watch again could hand back a new video track under the same publication and every `<video>` (main and pop-out) stayed on the old one, black. `VoiceVideo.sid` now includes the track id.
- **Whole-screen share (2026-10-13, phase H of the check):** the app now runs unmuted at volume 0.001 with chimes off (silent), and app-sound.exe on its window proves it is playing alex's 700 Hz voice (-69 dBFS). In two quiet runs the shared screen carried both programs (+55 dB) and alex's voice was at the floor (-1.7, -1.0 dB): **the call is left out of a whole-screen share in a real call.** A faint +12 to +16 dB hiss around the two tones showed at every pitch tried (440, 470, 2500, 600, 2000, 3000), mic or not, so it is codec noise, not Wes's mic. The H checks were changed to "does not stand out from the pitches within 500 Hz" but that version has NOT had a clean run: the one run of it caught real sound playing on the PC (floor -70 dB) and is void. Run it again on a quiet PC.
- **THE CALL IS IN EVERYONE'S SHARES, WES INCLUDED (Wes 10-13, late): "the same thing happens if i do it and you know all of my setup... everyone is experiencing this issue with sharing screens/apps/sounds." Brother wears a headset, no leak.** So `restrictOwnAudio` does not keep the call out on real PCs with the live client, and the checks above could not have caught it: the window phases ran the app with --mute-audio and phase H ran it at output volume 0.001, so a leak sits at the floor either way. Wes's PC has no mixing software (Realtek headphones, fifine mic; checked 10-13). Next, in this order: (1) re-run the check with the app at normal output volume, warning Wes first (it makes sound for ~10 s), and see the leak; (2) stop depending on Windows' exclusion at all: a whole-screen share with sound asks which program's sound to send and uses the helper (`app-sound.exe`, which records only that process tree), same as a window share. Nothing in the unreleased 0.5.8 has been tried by anyone yet.
- **Not proven:** a real friend on another PC; Wes's ears.
- **Waiting on Wes, each its own yes:** (1) desktop installer 0.5.8 (version bumped; main.js, preload and the helper exe changed): build, sign, publish. (2) client/server release with `scripts/release.sh` (web changes plus the 100-sound limit on the server; changelog entry `2026-10-19-app-sound`, redate if it ships another day).

## Previous pick-up (2026-10-10, late)

**BUILT, NOT DEPLOYED: round one of the audit fixes, plus a live-box check and a follow-up audit.** Wes: "do a massive audit on all systems and make sure all is in order and if things could be improved." Five agents in parallel, about 15 minutes wall clock. Commits 97f964f to 317d4f6 on main, pushed, nothing published, deployed or released.

- **Shipped locally (phases 1 to 7 and 11 of `docs/SPEC-audit-fixes.md`):** Pass-along store caps loops by files on disk and 4 MB a loop, lists from an in-memory index, constant-time key, ETag/304, oversized uploads answer 413 instead of resetting the socket (`docs/spikes/store/check.mjs`, 19 pass). Pass-along page escapes every name, releases the mic on Leave and Drop, tears down dropped layers fully, polls with If-None-Match. Server: sign-out and password change close the other sessions' sockets with 4001, login bucket keyed on the trimmed lowercase name, 60 frames per 10 s a socket, 10 uploads a minute and 500 MB unclaimed a person, invite preview limiter, first-run race serialized, push endpoint cannot be taken over, masks capped at 32 digits. Web: error boundary ("Something broke. Reload."), a bad gateway frame is dropped not fatal, API 401 signs out with "You were signed out. Sign in again.", online/pageshow/visible reconnect at once, a heartbeat unanswered in 10 s drops the socket. Box scripts (written, not run): `45-sshd.sh` root key-only, vault adopt of the store, the three activities units gated and disabled, backups carry `.env` and `livekit.yaml` and `backup-check.mjs` insists on them, `scripts/ship.sh` committed, `scripts/release.sh` runs typecheck and tests before signing (`--check-only` proven both ways). `docs/box/if-the-pc-dies.md` lists every private file and its second copy.
- **Proven:** typecheck clean; server 394/394, web 568/568, desktop 88 pass 47 Mac skips; the store and page checks above; `release.sh --check-only` stops on a type error and passes on the tree.
- **Not proven:** nothing has run on the box; the error boundary and 401 path were not opened in a browser; whether the lighter audio fixes the static is his ears.
- **Waiting on Wes, each its own yes:** (1) publish Pass-along: `bash scripts/activities/publish-pass-along.sh` (needs phase 3's vault adopt first, the publish now refuses otherwise). (2) Box, one at a time: `bash scripts/box.sh 45-sshd.sh`; `ssh -i ~/.ssh/scryproof root@68.183.16.145 systemctl stop pass-along-store`; `bash scripts/box.sh 20-vault-adopt.sh /var/lib/pass-along-store`; `bash scripts/box.sh 30-gate-services.sh scryproof-activities.service pass-along-store.service hero-line-relay.service`; `bash scripts/box.sh scryproof-unlock`; `bash scripts/box.sh 00-facts.sh`; then `bash scripts/box.sh 70-backups.sh`; `bash scripts/backup-pull.sh`; `node scripts/backup-check.mjs`. (3) Client release with a changelog entry dated that day ("Signing out now signs out everywhere"). (4) The box wants a reboot for the new kernel (44 packages waiting); after it, `bash scripts/unlock.sh`. (5) Two files have no copy off this PC: the SSH key and the LUKS header, commands in `docs/box/if-the-pc-dies.md`. (6) PR #8 can be closed (already in main) and all 14 remote branches deleted.
- **Live box at 07:00 UTC:** healthy, 18 days up, backups nightly to 10-09, certs to December, 435 MB memory free, fail2ban holding off 600 SSH guesses a day. Details and the nine new findings in `docs/AUDIT-2026-10-10-followup.md`; the small ones are queued as phase 7b in the spec.
- **Phase 7b built too (113749e, 983457b; Wes: "do what you think is best"):** server pings every socket every 30 s and the nginx timeouts are 120 s (site template changed; the router change is in `docs/bonesdeploy-fixes.patch`, hand-edited, not applied on the box, needs Alex or a box-side apply); push topic differs per device; no display name in the LiveKit token; limiters on password change and invite accept; every upload and download in `web/src/lib/api.ts` goes through the 401 sign-out path; `.gitattributes` keeps LF. Suite after: typecheck clean, server 398, web 571. GitHub tidied: PR #8 closed, 12 merged branches deleted, `activity-fullscreen` kept. Backups: Wes, "not super worried... that can be sorted later", so items 4 and 5 above are parked.
- **DONE ON THE BOX 2026-10-10 07:43 UTC (Wes: "1"):** `45-sshd.sh` (root is key-only, verified by a fresh login; the script's check now accepts sshd's alias `without-password`), store stopped, `20-vault-adopt.sh /var/lib/pass-along-store` (4 loops moved, now a bind on the vault), `30-gate-services.sh` on the three activities units (gated and disabled), `scryproof-unlock` restarted them. Facts after: six binds, twelve gated units all active, health ok, the Pass-along list and page answer 200. Not done: the reboot test, and the repo's edited `pass-along-store.service` is installed by the next publish, not yet on the box.
- **LIVE 2026-10-10 07:50 UTC on the activities host (Wes: "2"): Pass-along round eight plus the store and page fixes.** Published by the publish script (index, script, samples, loops all 200; store restarted on the new unit with the vault assert; the four loops still open). Proven live: the served script carries the If-None-Match poll and the mic disarm, a conditional GET answers 304, the list is unchanged. Not proven: his ears on the lighter sound, the vocals row with a real mic on the live page.
- **LIVE 2026-10-10 07:48 UTC (client 1791618424884, no new installer; Wes: "3"): the audit round-one app release.** release.sh ran its new gate (typecheck, server 398, web 571) before signing. Proven live: health ok, the box serves 1791618424884, the served bundle carries the What's new entry, the error screen text and the signed-out notice. Not proven live: a real sign-out from a second device, the 30 s server pings keeping a hidden tab alive through the router. On the box, the router still has no websocket timeout (60 s default) and the per-site nginx still says 75 s on /gateway (the template is rendered at site setup, not at deploy; `/srv/conf/scryproof/nginx.conf:118`). The server pings cover both now; the nginx numbers are belt-and-braces for Alex (router patch) and a hand edit plus `systemctl reload scryproof-nginx` (per-site) when convenient.
- **Next:** round two (phase 8 onward) from the spec. Parked by Wes: backups to-dos, the reboot.

## Mac app 0.5.9: Wes's 10-12..10-14 work merged in, built, notarized, installed on Trey's Mac, not published (2026-10-19, Trey's side, branch `mac-0.5.8`)

**What it is.** Wes's main as of 2026-10-14 (per-app share sound, pop-out streams, watch from the name pop-up, 100 soundboard sounds, the black-stream fix) merged into the Mac branch, which already carried the 0.5.8 Mac work below (microphone fallback, permission notices, frame-mic consent). One conflict, `desktop/src/main.js` `armPermissions`: both kept (a popped-out stream window may go full screen; everything else goes through `permissionDecision` as before). Version 0.5.9, because Wes's unreleased Windows build and the Mac build were both 0.5.8 with different code; the next Windows build from this tree should be 0.5.9 too.

- **On the Mac:** share sound stays off (`canShareSound` is Windows only), so `app-sound.exe` never runs and is not in the Mac bundle. Pop-outs and watch-from-pop-up come along (the preload's `canPopOut`). The Mac app bundles the merged client under Wes's last signed client version (1791618424884), so its What's new shows Wes's 10-12 entry, which already says the sound part is Windows only.
- **Checks:** typecheck clean, desktop unit 140 pass / 1 skipped, web 573/573 after the merge. `dist:mac` with `codex-pet-sidecar-notary`: app and DMG notarized (Accepted), DMG stapled. codesign strict OK, TeamIdentifier LRU27MC63Q, `spctl` "Notarized Developer ID", stapler validates the app, `syspolicy_check distribution` passes, entitlements only camera, audio-input, allow-jit. Zip sha256 561cd472…49d5, DMG sha256 701b49b4…a0af. `publish-mac.sh --dry-run` passes.
- **Installed** over `/Applications/Scryproof.app` on Trey's Mac (0.5.8 set aside), launched: window up, signed in, What's new card showing. Not tried by hand yet: popping a stream out, watching from the name pop-up, a call.
- **Not published.** `publish-mac.sh` runs only on Wes's word and needs `.env.box` and the box key, which are not on Trey's Mac (Wes's PC or Matt). At Trey's word (2026-10-19) the branch went to GitHub as `mac-0.5.9`, PR #10 into main; publishing stays Wes's call.

## Mac app 0.5.8: code done on the devbox, Mac build pending (2026-10-10, Trey's side, branch `mac-0.5.8`)

**What it is.** The Mac shell has not been rebuilt since 0.5.5 (2026-10-03); Wes's 0.5.6 and 0.5.7 shell changes (Activities full screen, Activities mic) are shared code and come along. On top: phase 15 of `docs/SPEC-audit-fixes.md` and the desktop review's low items. Built and unit-tested on Linux; nothing has run on a Mac, nothing is published, nothing is merged to main.

- **Activities frame microphone (finding 15):** `permissions-core.js` now answers 'grant', 'deny' or 'ask'; the game frame's mic is 'ask', and `main.js` puts up a native dialog ("Let the game at activities.scryproof.com use your microphone?", says it is not a call and not encrypted end to end), once a session an origin; a refusal holds 10 s so a looping game cannot keep it coming back. Electron asks the request handler before the synchronous check handler (seen under xvfb with a fake device), so the check (true only after consent) cannot block the dialog. This is shared code: Wes's next Windows installer gets the dialog too.
- **Mac DMG fallback (finding 24):** `sign-installer.mjs --mac` also hashes `Scryproof.dmg` and signs it under its own words (`scryproof/desktop-installer-mac-dmg/v1`) beside the zip's, so a 0.5.5 app reads the new manifest as before. An app that cannot swap itself now fetches the DMG (size-capped), checks it against that hash, keeps it as `Scryproof-<v>-mac-arm64.dmg` in the shell-update folder, re-checks at Restart and opens it (`shell.openPath`); a DMG that does not match is deleted and never opened; a manifest with no DMG block opens the link as before. `publish-mac.sh` refuses a manifest without the DMG block or whose DMG hash does not match.
- **Recovery signing key (finding 26):** `readManifest`, `readInstallerManifest` and `readMacInstallerManifest` take one PEM or a list; `main.js` loads `update-key-recovery.pub.pem` and `update-key-mac-recovery.pub.pem` when they exist. `npm run mac-update-key -- --recovery` makes the Mac one (private half for the password manager, public half to commit). Wes's recovery key is the same shape, when he wants one.
- **Smaller:** the client update download is counted while it streams and dropped past 40 MB (the server's content-length is no longer taken at its word); a page that dies (`render-process-gone`) is reloaded once, not again within a minute; `entitlements.mac.plist` drops `allow-unsigned-executable-memory` and `disable-library-validation` (every binary in the bundle, uiohook's included, is signed by our team); Electron 44.5.1 (44.7.0 passes the 7-day install gate from 2026-10-14); version 0.5.8 (also the next Windows number); `dist:mac` and `notarize:mac:dmg` take `APPLE_KEYCHAIN_PROFILE` (Trey's Mac has `codex-pet-sidecar-notary`, not `scryproof-notary`).
- **Proven (devbox):** desktop unit tests 140/140 under xvfb; each new check broken once and seen red (frame mic 'ask' not 'grant'; DMG block signature; recovery key; downloaded DMG checked; kept DMG re-checked at Restart; stale DMG tidied; checked DMG opened instead of the link); the main process boots under xvfb with the new imports. Not run: `test:voice`, `test:desktop` (unchanged paths).
- **Done on Trey's Mac 2026-10-10 13:36 ET:** recovery key made (public half committed as `desktop/src/update-key-mac-recovery.pub.pem`; private half at `~/.scryproof/mac-update-recovery-key.pem` until Trey moves it to the password manager and deletes it). `dist:mac` with `codex-pet-sidecar-notary`: app notarized, DMG notarized and stapled, zip 126 MB sha256 24bcf31d…, DMG sha256 902ecd69…, manifest carries the DMG block. Checks: codesign strict OK, TeamIdentifier LRU27MC63Q, `spctl` "Notarized Developer ID" (Gatekeeper is off on this Mac so it also says override), stapler validates app and DMG, `syspolicy_check distribution` passes, the shipped entitlements are only camera, audio-input and allow-jit, and the native modules in the bundle (uiohook included) are signed by our team. `publish-mac.sh --dry-run` passes. The 0.5.5 app was kept at `desktop/release/mac-arm64-0.5.5-kept/Scryproof.app` for the self-update check. 0.5.8 installed over `/Applications/Scryproof.app` and launched: process alive with a window after 15 s, no crash report, so the tightened entitlements did not stop the launch. Not published.
- **Found and fixed on the Mac 2026-10-10 14:30 ET: every voice join dropped itself 250 ms after the media connected, with no reason shown.** Not the build: 0.5.5 did the same. The gateway frames (captured over the debugging port on a repo-run copy of the client) showed the client sending its own leave; the cause was the microphone chosen in voice settings, saved as a device id the browser no longer knows (Trey's Mac lists eight inputs, none with that id), asked for as an exact match. The browser's OverconstrainedError has an empty message, so the panel's error line was blank. Commit 0ef5c0f: calls fall back to the system default the way voice notes already did (one helper, `openMicrophoneOrDefault`), clear the stale choice, and show "Your chosen microphone was not found, so the system default is in use…"; the no-choice constraint is an explicit `ideal: 'default'` because LiveKit fills an unset deviceId from the room's capture defaults (the first version of the retry asked for the dead device again); microphone capture errors now carry words. Proven live from the repo-run client by script: call up for 8 s with the notice, saved id cleared, Leave works. This is shared client code: Wes's Windows users hit the same wall when the mic they picked is unplugged, so it belongs in his main too. The Mac app was rebuilt with it (zip sha256 feee1763…, DMG 82ae9d5e…), all checks passed again, installed and launched; Trey's saved choice was already cleared by the repo-run test, so his copy joins either way.
- **Second Mac finding, 2026-10-10 15:15 ET: push-to-talk was dead because macOS held a stale Accessibility grant.** Trey's voice mode is push-to-talk (Slash). On join the app put up the macOS Accessibility prompt; System Settings showed Scryproof already listed and on, yet the system log said `Failed to match existing code requirement for subject com.scryproof.desktop and service kTCCServiceAccessibility` (and the same for ScreenCapture): the entries were recorded by an earlier build with a different signature, so the switch looked on while the current app was refused. Cleared with `tccutil reset Accessibility com.scryproof.desktop` and `tccutil reset ScreenCapture com.scryproof.desktop`, app relaunched, prompt came fresh, Trey turned it on; push-to-talk then worked with Scryproof in front and with another app in front. Commit e7c5f8f: both in-app notices now say "if Scryproof is already listed and on, turn it off and on again: macOS kept the entry from an older copy" (copy only). The Mac app was rebuilt, notarized and checked with it at 15:38 ET (zip sha256 0b1efa82…, DMG bd5a81b3…; these are the artifacts to publish); installed over Trey's copy once his testing was done. The 0.5.5 → 0.5.8 self-update will not hit this (same designated requirement), but anyone who ran the first Mac builds will. Not fixed, noted: when the shell cannot hear the key (`holdPushKey` returns null while Accessibility is granted) the page gives up silently; a notice there would help. Also the system default input on Trey's Mac is the HyperX, so the microphone fallback picked the right device.
- **Still not proven, Mac only, in order (steps 1 and 2 are done above):** (1) `npm run mac-update-key --prefix desktop -- --recovery`, commit the public file. (2) `APPLE_KEYCHAIN_PROFILE=codex-pet-sidecar-notary npm run dist:mac --prefix desktop`; the codesign/stapler/spctl checks under "Mac release"; `publish-mac.sh --dry-run` (it now checks the DMG block). (3) Install over `/Applications/Scryproof.app`, launch: the app opens, the keychain prompt once, mic and camera in a call, push-to-talk with another app in front (Accessibility). If it will not launch or push-to-talk is dead, the entitlements are the suspect: put `disable-library-validation` back first, rebuild, then the other. (4) Activities → Pass-along → Record: the dialog appears once; Allow records; Don't allow shows the page's no-mic text and asking again within 10 s is refused without a dialog. (5) A real call with Wes or Matt. (6) After publishing (Wes's word): keep a copy of the 0.5.5 app, launch it, see it fetch the zip and Restart into 0.5.8; and a copy dragged to a folder it cannot write (or opened from the DMG) gets the checked DMG opened for it.
- **Also ours:** `STATE.md` at the root and `.beads/` (our work ledger) are on this branch; they are not part of Wes's workflow and can stay out of the PR to him.

## Previous pick-up (2026-10-10, early)

**NEXT was: build from `docs/SPEC-audit-fixes.md`** (Wes: "put it a build order. im gonna clear context and continue"). It is the build order for the 37 findings in `docs/AUDIT-2026-10-10.md`: round one (store hardening, page leaks, vault and gating on the box, backups carrying the env, revoke closes sockets, error boundary, release gate) then rounds two and three. Start at phase 1. Nothing is published, deployed or released without his word for that step.

**BUILT, NOT DEPLOYED 2026-10-10 ~03:00 ET: lighter sound and vocals that explain themselves.** Wes: "when you have a lot going on its starts to get taxing... Its just goes super staticky like when something is overloaded" and "the vocals don't seem to work or maybe i just don't understand. make it make more sense". Sound: one shared convolution reverb that every part sends to (was one convolver a part, pads and melodies carrying up to 7 s of impulse each), one limiter a layer (was one a part), play-head cells gathered once a draw instead of two page-wide searches a tick; a "sound load" readout appears next to the limiter dot when the browser reports render capacity (Edge/Chrome do not yet; harmless). Not proven: the headless run cannot see the audio thread (browser CPU stays under 6% at 15 layers), so whether the static is gone is his ears. Vocals: the row now carries a status line at every step (press Record; waiting for the top, N beats; recording, sing now, loop is N s; got N s), a live mic bar, Record again and Play it buttons, and failures name their cause (app too old, browser blocked, no mic). Proven locally with the fake mic (`loops7.py`, `vocals.py`; shots `docs/shots/passalong-proto-8-vocals*.png`). Publish with `scripts/activities/publish-pass-along.sh` on his word.

**LIVE 2026-10-10 02:11 ET (client 1791612573604, no new installer): the app side of round seven** (Wes: "Ok deploy"). Picker description now "One eight-count, built a layer at a time. Add as many as you like, or save one and pass it on." and a What's new entry dated 2026-10-10 (any number of layers, Save it, creator delete, who is working). Checks: typecheck clean, web 561/561. Proven live: health ok, the box serves client 1791612573604, the served bundle carries the new picker text. The page itself went live at 03:30 UTC, block below.

**LIVE 2026-10-10 03:30 ET on the activities host (release e155a299e35b, no app release): Pass-along round seven** (Wes: "Hold off on the longer song thing. Not just delete a section but also delete a song if its shit. Then deploy"). Published by the publish script (index, script, samples, loops all 200; store restarted, the four existing loops still open). Proven live by the headless two-person run through B's vocals save: A starts a loop, adds bass and two melodies, saves one then all, sees Delete; B jumps in, adds kicks (the live API shows "Matt is on kick & snare"), records vocals with the fake mic, saves; a loop opened by link shows all five layers with the clip (shot `docs/shots/passalong-loops-live-7.png`). Delete proven on the live store with curl: 403 without the key, 200 with it, 404 after. The test's last step (A returning and deleting through the page) flaked on live latency (stale list read right after Leave; the test, not the page); robot loops were removed from the box by hand. Deleting a whole song was already in round seven (creator's Delete, two clicks). Sections (the longer song) are ON HOLD in the spec below. Not proven: Wes and a friend on real devices; his vocals report is still open (part A of the spec is the instrumented fix).

**PLANNED 2026-10-10 ~01:10 ET: Pass-along round eight.** Wes: "plan the build for all these. don't deploy but get ready to." The spec is `docs/SPEC-pass-along-song.md`: A vocals instruments first (mic meter, countdown, got-N-seconds, Play it, named failure text; checked with a real mic locally and against the live site), B sections as the longer song (store `sections`+`order` with migration on read, section strip, song line A A B A, per-section chords, Play the song), C six cheap UI improvements (sticky bar, Copy link, name before save, compact saved layers, phone width, saved toast), D delete a section, E presence names the section, F app audio from `docs/SPEC-app-audio.md` as its own run at version 0.5.8 (a new installer). Publish checklist is at the bottom of the spec; the box was checked read-only (store active, 4 loops, live release 9191a93, installer 0.5.7). Nothing runs until his word.

**BUILT, NOT DEPLOYED 2026-10-10 early: Pass-along round seven.** Wes: "Ok again don't deploy till i say so. I think we kinda just let people add as much as they want to the song... we should think about how to turn this into a longer thing/song. Maybe some more UI improvements. Then also let the creator delete one of the projects aka songs. Then how does it work when multiple people are working. Also i don't think the vocals work." Built in `docs/spikes/passalong.js` and `store/store.mjs` (local only, proven by a headless two-person run with a fake mic, shot `docs/shots/passalong-proto-7.png`): layer kinds are templates and anyone adds any number of layers (ids `<kind>-<6 chars>`, 24 a loop), each with Save it / Clear / Drop it plus Save all mine; saved layers lock and show compact (knobs behind a button); the creator gets a key on create (localStorage `pa.key.<id>`) and a two-click Delete on the list and in the loop (DELETE with x-key); who-is-working presence (POST working every 20 s while you hold unsaved layers, 60 s expiry, shown at the top and in the list); the poll merges new saved layers under yours instead of waiting for you to finish; 409 only on an id clash, retried with a new id. Old fixed-id loops still load (melody2 maps to melody). NOT published: Wes decides. Vocals: he says they do not work; his desktop app needed 0.5.7 for the mic, and the page now names that in the no-mic message; waiting on what he saw. Open design: a longer song (sections chained, see the reply of 2026-10-10) is thinking only. Also from Wes tonight: "when i stream spotify and include sound...it shows other games volumes" = the unbuilt `docs/SPEC-app-audio.md`.

**LIVE 2026-10-09 23:45 ET (client 1791589349625, installer 0.5.7 published, sha256 243cb6f9b1459d3f3c442565f116b30f79ae63c5d55f4ed390f322ec3ad3b284): Pass-along round six, from Wes trying it in the app.** His words: "make the volume significantly quieter in general", "Let people add vocals", "let people add more than one melody", "Give more range in the scale aka sometimes i wanna go to a lower octave. maybe just let you zoom in / out", "To put it at a reasonable volume you have to put it at like 10%". Built (9191a93): master gain is now slider squared times 0.4 (half way is 0.1); bass, pads and both melodies have three to four octaves of rows with a 15-row window and higher/lower buttons (notes outside the window are counted in the label, row indexes are absolute so saved notes keep their pitch); a second melody layer; a vocals layer that records one loop from the mic (armed at the top of the loop, stopped one loop later) or takes a dropped/picked sound file, stored base64 in the loop (1.2 MB cap, store body 1.8 MB, front nginx 2m), with a start box and the usual knobs. Mic plumbing: activities nginx Permissions-Policy `microphone=(self)` (publish script seds it), the app frame allows `microphone` (client release), and the desktop shell lets a frame from the activities origin ask for audio only, never video (`permissions-core.js`, test added) which is installer 0.5.7 (built, signed, published; Windows apps offer it within the hour; no Mac build). Page and store published and proven live with a two-person run that includes a vocals file. Earlier the same night, the first app try crashed on a redraw after a successful save: errors now print on the page, storage is guarded in frames, and a saved pass is never reported as failed. Shot: `docs/shots/passalong-loops.png`.

**LIVE 2026-10-09 ~22:40 ET on the activities host, no app release needed: Pass-along loops for friends.** Wes: "an individual session that's like saved... I finish my part... someone else can jump in pick up that session do the instrument they want... over the course of the day people can jump back in and see how it's progressing." Built: `docs/spikes/store/store.mjs`, a zero-dependency node service (`pass-along-store.service`, own user, unix socket, `/var/lib/pass-along-store/<id>.json`, one file a loop, 14-day keep, 64 KB bodies, inputs clamped), proxied by the front nginx at `/pass-along/api/` (block in `infra/activities/router.conf`, inserted by the publish script, same shape as Hero Line's relay). Page: a name box, "Start a loop for friends" (named, saved), the loop list with who did which layer, Jump in / Listen, a paste-able link `?s=<id>`, "Leave", a 15 s re-check while you hold nothing so a loop grows on screen. First save of a layer wins; a late second save gets a 409 and the page says who beat them. Dropped .wavs never travel (fall back to the kit's first sound). Solo stays local and unsaved. Proven: headless two-person run locally and on the live site (A starts, takes bass, sets 96 bpm, passes, leaves; B jumps in from the list, takes kicks, plays, passes; A returns by link and sees both; 409 on a passed layer). Robot loop deleted from the box afterwards. Shot: `docs/shots/passalong-loops.png`. Not proven: Wes and a friend on real devices. App released 22:33 ET (client 1791585098034, no new installer) so What's new describes saved loops (Wes: "sure deploy").

**LIVE IN THE APP 2026-10-09 21:53 ET (client 1791582729265, no new installer): Pass-along in the Activities picker, and the Trundle region rotation rode along** (Wes: "i need to try in the app so can we deploy what i was testing earlier?"). Commit 55f4365: picker entry `pass-along` in `web/src/lib/activities.ts`, the page now posts `scryproof-activity` ready to its parent (without it the app shows loading for two minutes then an error), changelog entry retitled. Page republished with the publish script first. Checks: typecheck clean, web 561/561; the served bundle carries the picker text. Not proven: Wes opening it inside the app (audio start inside the sandboxed frame, touch on the phone PWA). Earlier the same evening, before the picker entry:** the Pass-along prototype at https://activities.scryproof.com/pass-along/** (Wes: "get it on scry so i can test there", "with what we have now we can push to git though right?"). Fifth cut of the day: five layers (bass, kick & snare, hats & claps, pads, melody), solo or pass-along with pick-your-layer, BPM set by whoever has the turn, real CC0 drum one-shots (52, three kits, `docs/spikes/kombinat/samples.js` made by `docs/spikes/pack-samples.py` from github.com/Boochi44/free-drum-samples), per-sound effects with tabs, drop-your-own-wav on a drum row (his FL Studio packs live at `C:\Program Files\Image-Line\FL Studio 2024\Data\Patches\Packs\Drums`; usable by him, not shippable). Published by `scripts/activities/publish-pass-along.sh`: tarball to `/srv/sites/scryproof-activities/pass-along/releases/<id>` with a `current` link, a `location ^~ /pass-along/` block added to `/etc/scryproof-activities/nginx.conf` (repo copy synced), reload. The page script had to move out of the HTML into `passalong.js` because the host's CSP has no unsafe-inline for scripts. Proven live: index, script and samples answer 200, headless Edge plays a kick and a bass note under the CSP with no errors. Not proven: a real person, a phone, and whether audio starts inside the app's game frame (the sandbox allows scripts; no picker entry yet, so it is a browser URL for now). Not in the Activities picker: that needs a client release, which Wes said is not ready ("Not ready for that yet"). Still owed: key/chords rotating or chosen; blind vs hear-what's-there; samples that are not 0.25 s trims (VCSL is the next source).

**LIVE 2026-10-09 21:53 ET with the Pass-along release (7496721): Trundle routes start round the world.** Wes: "most games are based in africa/parts of europe. Can we expand that a bit?" Cause: the start was picked from all 158 bordered countries and Africa plus Europe are over half of them. Now `TRAVLE_REGIONS` in `shared/src/travle.ts` (Americas 24, Europe 43, Asia 42, Africa 49) and `travleRegion(day, leg)` turn through the four, so a day's three routes start in three different parts; the far end is unconstrained. Test proves every bordered country is in exactly one region. Changelog entry dated 2026-10-09: redate it if it ships later. Days already in `travle_days` keep their old pairs. Waiting on Wes's word to release. Same session: Wes pitched a pass-along song activity (one person a layer, BPM and bassline first, an 8-count built over a day); logged in the milk-project inventions file. Then built as a one-page prototype, four cuts in one evening from his feedback: `docs/spikes/passalong.html` (b2d4af8), sounds and effects copied from Kombinat (`CodeProjects/Music`) into `docs/spikes/kombinat/`. Has: solo or pass-along, pick any free layer, set key and chords (A minor, Am F C G) with chord tones tinted, drag note lengths, 1/32 grid, per-layer sound presets (19 new ones written in Kombinat's preset format, could go back to that project), six easy effect sliders, per-layer volume plus a listener-only "hear at" volume and an overall volume, a limiter per layer and one over all, three new drum kits with a compressor on the drum bus. Wes: "This is really cool though." Still owed: drums are synthesized and he finds them weak; the real fix is a vendored CC0 sample kit for the app version. Not decided: does the key rotate daily or does the first person pick it; blind or hear-what's-there. Shots: `docs/shots/passalong-proto-4.png`.

**LIVE 2026-10-08 21:57 ET (client 1791510865098, installer 0.5.6 published): the X on the minimized game pill, and full screen for games in the desktop app** (Wes: "I think we got something ready to deply"; then "Yea both"). Two changes. (1) `Activities.tsx`: the minimized pill is now Return plus an X that opens the End activity dialog, with a What's new line under the Hero Line entry. (2) Hero Line's FULL SCREEN button did nothing in the desktop app (Wes's screenshot): `desktop/src/permissions-core.js` refused every permission to a game frame, fullscreen included, and the game's fallback (open its own tab) is blocked by the frame sandbox, so only a six-second message showed. Now a sub-frame from `https://activities.scryproof.com` may ask for fullscreen and nothing else (mic, camera, screen, notifications still refused; test added). That is a shell change, so desktop 0.5.6 was built, signed (installer sha256 b0fc9894828210f14f8fad6e8162c0a9e39aa5aa83b9009f4a65c087e46f91f3) and published; Windows apps offer it within the hour. Checks: typecheck clean, web 561/561, desktop 87/87 on Windows. Proven live: health ok, the box serves client 1791510865098, the served bundle carries `activity-resume-end`, `/download/installer.json` says 0.5.6. Not proven: nobody has pressed FULL SCREEN in an updated desktop app yet. Mac: no Mac build has ever been published to the box (`/download/installer-mac-arm64.json` is 404); Trey built 0.5.5 and installed it by hand, and publishing needs `.env.box` and the box key (this PC or Matt). Trey rebuilds 0.5.6 from main with `dist:mac` and installs it himself; Wes sends him the note. Hero Line's own fixes tonight (full-screen message naming the direct link, no 'ended' at game over so the audit stays visible) were already live via the game's publish script before this session.

## Previous pick-up (2026-10-08, early)

**LIVE 2026-10-08 02:09 ET (client 1791439679455, no new installer): Hero Line in the Activities picker** (Wes: "yea go ahead and deploy"). Branch `hero-line-activity` merged into main: the picker entry in `web/src/lib/activities.ts`, the repo copies of `infra/activities/nginx.conf` (the `/hero-line/` static block) and `router.conf` (the `/hero-line/ws` websocket proxy to `hero-line-relay.service`), both already installed on the box by the game's own `deploy/install.sh`. Nothing in the server, gateway or database changed. Checks: typecheck clean, web 561/561. Proven live: health ok, the box serves client 1791439679455, the served bundle carries the Hero Line picker text, `/hero-line/` and `/drain-the-swamp/` answer 200 on the activities host, `/hero-line/ws` answers 426 without an Upgrade header (the relay is up). Wes opened it from inside the app and played single player: "single player works." Not proven: two real people on real connections have not played a multiplayer game yet (phase 5 in `hero-line/docs/MULTIPLAYER.md`). The game lives in its own repo, https://github.com/MilkManManiac/hero-line (private); the picker only points at `https://activities.scryproof.com/hero-line/`.

## Previous pick-up (2026-10-06, late)

**LIVE 2026-10-06 02:34 ET (client 1791268341314, no new installer): the friends' feedback batch** (Wes: "review and if its good deploy"). Fable's review changed one thing: an open secret poll now sends its counts as zeros, not null, because an app that has not taken its update yet would have crashed to a blank screen on a null (no error boundary; updates wait for the person's click). The client hides the zeros by the poll's `visibility`. Checks after the fix: typecheck clean, server 384/384, web 561/561. Proven live: health ok, the box serves client 1791268341314, and the served bundle carries the mic volume slider, the secret-poll text and the What's new entry. Not proven: nobody has used mic volume in a real two-person call, or voted on a `/poll~`, on the live site yet. Branch `oct6-feedback` is merged into main. Built from friends' feedback screenshots (Wes: "Took a few screenshots of bugs/suggestions... make a plan to fix"; then "at the very least you can start building and ill have fable review and deply later as needed").
- **Message box at half-screen** (squii: "it makes that big ass chat box half the time... I keep is on half the screen"). Reproduced at 960 px: the label plus buttons squeezed the textarea to about 60 px, so every word wrapped and the box grew to 340 px. Fix in `styles.css`: textarea `min-width: 8rem`, `.composer` is a size container, and the `# channel` label hides under 560 px. `Composer.tsx` also re-measures the height on width change (ResizeObserver). Same pass: `.main-topic { flex: 1 1 0 }`, because the channel name was drawn over the topic at 960. Before and after shots were checked by eye and not committed.
- **Mic volume** (Wes: "OPtion to boost your own audio. aka the quiet matt bug"). `micVolume` (0.5 to 3) in voice prefs, a slider under the meter in Voice settings, and a clipping warning held for 2 s. In the call it is the gain on `MicProcessor`'s `guarded` point (after the guard, before the changer), so changing it rebuilds nothing. `needsProcessor` is true when it is not 1. The Hear it preview includes it. Not proven: a real call with two people.
- **Stream/music volume capped at 200%** (Wes: "Noone wants to listen to a stream at anything over 200%"). `MAX_STREAM_VOLUME`/`maxVolumeFor` in voice-prefs. Saved values over 200% load as 200%. Voices stay at 400%.
- **Who voted** (forgwizard). Polls are now 'shown' by default: hovering an option lists the names. `/poll~` is secret: no counts or names until closed, then counts only. Polls made before today stay 'anonymous' (no `visibility` stored). RSVPs carry voters, and hovering Going/Maybe/Can't lists names. All decided server-side in `services/polls.ts`. Composer's encrypted-channel guard now catches `/poll*` and `/poll~` too. Gaps: the event details window doesn't list names; tooltips are native `title` (a disabled closed-poll button may not show it in Firefox).
- **Matt's volume resetting** (Wes: "each time matt jumps in a call it defaults back to standard"). **No code change: no cause found.** Per-person volumes are saved in localStorage by user id and applied on `TrackSubscribed` (`savedVolume`), and nothing clears them. Wes uses only the desktop app, so separate storage is ruled out, and a reload keeps localStorage (fixed `app://scryproof` origin). He declined a read of the app's Local Storage and will retest and report. Best remaining guess: Matt switches devices, and his mic level differs per device. Wes's saved volume for Matt is keyed by Matt's user id, so it follows Matt to any device, but a quieter laptop mic sounds like a reset. Matt's new Microphone volume is saved per device too, so he would set it once on each.
- **Specs written, not built:** `docs/SPEC-app-audio.md` (share only the picked program's sound; Wes: "RL audio coming through when streaming spotify", "yea that was rocket league"; our own C# helper built with the csc.exe that ships with Windows; needs a new installer) and `docs/SPEC-stream-chat.md` (temporary comments on a stream; livekit-client 2.22.3 can encrypt data messages, which Phase 0 must prove before the UI says encrypted). Each spec has an open question: whether "que" meant a song-request queue (stream chat), and whether the window id carries the real handle (app audio, Phase 0).

## Live earlier (2026-10-06)

**LIVE 2026-10-06 00:38 ET (client 1791261436352, no new installer): Matt's music listener avatars and live level meters** (PR #9, section below; Wes: "deploy"). Merged with no code changes; typecheck clean, web 560/560. What's new entry re-dated to 2026-10-06 so `release.sh` would accept it. Proven live: health ok, the box serves client 1791261436352, and the served bundle carries the presence topic and the What's new entry. Not proven: nobody has opened the mixer in a real call on the live site yet. PR #8 (Trey's Mac older-server fix) still shows open on GitHub though its code is in main.

## Trey theme live (2026-10-04, ~03:25 ET)

**LIVE 2026-10-04 03:23 ET (client 1791098537801, no new installer): the Trey theme** (Wes: "yea its good deploy it"). Proven live: health ok, the box serves client 1791098537801, `/backdrops/trey.jpg` matches the local file byte for byte (165917), and the served bundle carries the theme CSS and its What's new entry. Not proven: nobody has picked it signed in on the live site yet. Below is how it got here, over three passes. First pass (Wes: "call this the trey theme. Go nuts with the alive funtion. Fire effectts. maybe some snow, stars going nuts, cluonds"). His notes on it: "it kinda droppped the fire from the zoom in. I want to keep that. Then drop the snow and the like wild bursts from the stars. Twinkles are great. Shooting stars are great. Fire effects seemed great. Maybe add some clounds moving. Maybe some dark birds flying."

- **Painting:** his picture is `assets/gen/trey-a.jpg`. It is served as `/backdrops/trey.jpg` at 1376x871: the picture at 1376x771, plus 100 px of blurred snowfield underneath so the fire clears the composer, with both sides faded to `--bg`. It was built by a one-off PIL script (not committed; the steps are in the trey-scene.ts header).
- **Fitted to height:** unlike every other theme, this one is fitted to the window's height (`background-size: ... auto 100%` in `trey.css`; `trey-scene.ts` resize uses `height / IH`), not cover. So a wide window never zooms the fire out. Wide windows get plain night colour at the sides, under the side panels.
- **What moves** (`trey-scene.ts`, word `trey`):
  - star twinkles over sky only, plus self-drawing constellations
  - the great star breathing, with shimmering rays (no nova, no flares, no drips: Wes, third pass)
  - shooting stars every few seconds, and showers
  - lightning flashes inside the dark clouds
  - cirrus streaks across the sky, loose cloud wisps drifting past the cloud wall, and a light band along the lit rim
  - dark bird flocks
  - fire flicker, slow rising sparks and smoke (the pops were cut as too explosive)
- **Removed:** the snow, the nova and the star flares.
- **Checks:** web tests 556/556, typecheck clean.
- **Next:** nothing pending on it. Trey picks it under Themes.

![Trey theme](shots/theme-trey.png)
![The scene alone](shots/theme-trey-scene.png)
## Music listener avatars and live meters (2026-10-04, Matt, PR #9)

Implemented in `bacb143`. Matt approved publication; pushed on `feat/music-listeners` and opened [PR #9](https://github.com/MilkManManiac/Scryproof/pull/9) for Milk to review and merge. Not deployed.

Built on `63f48b3`, after the call mixer release. Each music source now shows a row of listener avatars and a count beneath its fader; the sharer sees the same row on their own Music together card. Uses the existing profile avatar, with initials as a fallback and names on hover. Rows wrap on narrow screens. Listening is opt-in and visible to everyone in that call, explained beside Share music.

Presence means the current music publication is selected, subscribed, unmuted, and has nonzero music and master volume while undeafened. It cannot prove that someone's physical speakers are audible. Stop listening, zero volume, deafen, leaving, and ending/restarting a share remove the relevant indicators. Old clients do not report presence until they receive the client update. No new installer or server migration is needed.

Transport: bounded, reliable LiveKit data messages carrying only publication IDs, authenticated to the room participant that sent them. This is ephemeral call metadata, **not end-to-end encrypted data**; media encryption is unchanged. No database or browser-history storage. Full snapshots, targeted replies for late arrivals, ten-second refreshes and a 35-second expiry repair missed updates; ended publications cannot transfer an audience to a new share. Leaving clears all presence and pending sends check their room before publishing.

The mixer also has live RMS level bars with numeric dBFS for every voice, music/stream source, soundboard and overall call output. Green moves into amber/red near full scale; the visible range is −60 to 0 dBFS, with readings above 0 retained numerically. Individual source levels include source and master gain. Aggregate output and soundboard levels are measured from summed audio, including local clips. Analysis-only branches leave speaker routing and E2EE unchanged. One 50 ms loop runs only while the mixer is mounted, skips hidden pages, updates meter DOM without re-rendering the call, and clears on close; transitions respect reduced motion. These levels stay on the listener's device.

Verified locally: typecheck, all 60 web test files, and the expanded `scripts/mixer-check.mjs` with real Chrome tab capture against the isolated development API and LiveKit. Three participants proved late-join snapshots, opt-in, multiple avatars, payload identity isolation, removal on departure/mute/zero-output/deafen, heartbeat repair after an injected send failure, and no inherited audience on restart. Real decoded signal proved 400% gain (15.8× energy and roughly +12 dB), half master output (−6 dB), mute/deafen/wrong-key silence, screen audio and remote/local soundboard meters. Capture failure, cancellation, leave-during-capture and SDK unpublish cleanup passed with no browser runtime errors. The original regression expected `idle` after leave; current main uses `ended`, so the test now checks that state. Review caught the lazily created mix missing the first joiner's local soundboard tap; mix initialization is now shared by local clips and inbound audio, and the regression proves both.

Desktop and 390px layouts were visually inspected in Chrome. Seeded users have initials; actual photos use the existing Avatar component. Native desktop, Safari and physical phones/tablets were not tested for this addition. Production web build passed (existing large-chunk warning). Screenshots: `docs/shots/music-listeners-desktop.png`, `music-listeners-sharer.png`, `music-listeners-mobile.png`. Not deployed; Milk retains merge/release review.

## Before that (2026-10-04, ~01:30 ET)

**LIVE 2026-10-04 01:19 ET (client 1791091058650, no new installer):** Matt's mobile Activities (PR #5), Matt's call mixer + opt-in music (PR #7), Trey's Mac desktop app + same-account call takeover + older-server fallback (PRs #6, #8). Merge fixes by Claude: (1) `updateVoice` now sends `tabId`, so a mute/deafen click on a fresh gateway socket during reconnect can't end your own call as "moved"; (2) `VoiceCall.retireOtherDevices` (voice-crypto.ts): a person's new device only retires their old one once it is trusted (pinned or approved). An unapproved, possibly server-forged device no longer evicts the real one; test updated. Mac-only desktop tests skip on Windows.

Proven live: health ok, the box serves client 1791091058650, and the served bundle carries the mixer, the mobile Activities layout, the Mac changelog entry and the `voiceOwnership` handling. Not proven: nobody has used the mixer, music sharing or a device takeover on the live site yet.

**Next:** Trey publishes the Mac build (`scripts/publish-mac.sh`). The Drain The Swamp touch fix waits on Matt pushing `fix/scryproof-mobile-activities` (the hosted game source exists only on his PC).

**Open follow-ups from review (non-blocking):** Mac DMG fallback isn't checked against the signed manifest; Mac entitlements `disable-library-validation` and `allow-unsigned-executable-memory` are probably unnecessary; `ownerTabId` is broadcast in presence to everyone; LiveKit token routes don't check call ownership (only affects your own account, never decryption). Mac shell is 0.5.5, same number as the Windows installer: bump before the next Windows installer.

## Mac release

**2026-10-03 night: the Mac app could not join calls on the live server. Fixed in 494fb7e, rebuilt, and reinstalled on Trey's Mac.** Trey joined a real call with Wes and Matt from the Mac app. Their tiles flickered "Securing…", and approving him changed nothing. The cause: the Mac app bundles this branch's web client (`app://scryproof`), but talks to the live server, which runs GitHub's `main`. This branch's client waited up to 10 s for a `voice_owned` reply that only this branch's server sends. So it timed out, tore the call down, and rejoined every 2 s. It never reached the LiveKit connect, and every rejoin rotated everyone's keys. The bundled client also carries the same version number as the live signed client (1790919141588), so the live client never replaces it. The live client has a separate bug, fixed on this branch but not deployed: after a mid-call Approve, the approver never asks for the newcomer's key again. Until the deploy, one person leaving and rejoining works around it.
- **The fix.** This branch's server now advertises `voiceOwnership: true` in `ready`. The client tracks that per connection (`web/src/lib/voice-ownership.ts`). On a gateway without it, a join or resume sends the intent and counts as owned at once, as the pre-branch client did. On a gateway that has it, nothing changes. Against an older gateway, two more cases are handled. A DUPLICATE_IDENTITY kick (another copy of this client on the same account took the seat) ends the call quietly as 'moved', with no leave sent, instead of fighting for the seat. A deliberate Join of a room the server already holds sends a leave first, because gh/main only rotates the epoch when the room changes, so without the leave the rejoin would never get keys. A `ready` from a socket that has since been replaced is ignored. On the old server, a displaced copy goes idle without the "moved" message.
- **How it was built.** A Sonnet worker in three rounds. Three Opus reviews each said READY: round 1 found the ping-pong between two copies of the client, round 2 found an untested reason guard, and round 3 found nothing material. The rejoin finding came from the real-browser run.
- **Real browsers against the live server's code** (devbox: gh/main 765af00 server and LiveKit 1.13.6, with `scripts/voice-check.mjs` pointed at it). The client before the fix (05e72de) got stuck on "connecting" on both sides, failing 1 of 2, which reproduces Trey's call. With the fix, 115 of 125 pass: E2EE, keys, audio, camera, screen share, three people, DM calls, and recovery all pass. The 10 failures are same-account device-takeover checks, which need this branch's server by design. For a baseline, gh/main's own client against its own server passed 88 of 91; its 3 failures are the known tour-backdrop zoom harness issue.
- **Gate** (devbox, fresh clone of 494fb7e): typecheck clean; server 379/379, web 548/548, desktop 133/133 under xvfb. `test:voice` against this branch's own server: ALL PASS (125). The first run failed 1 check, "old device loses both sockets", which counts sockets cut by the harness's network block; it passed on the rerun and in every earlier run, so it reads as a timing flake.
- **Still open.** Deploying this branch's server needs Wes. A real two-person call from the Mac app against the live server is the check only Trey, Wes and Matt can run.

**2026-10-03 evening: Mac checks of Matt's merged features, then rebuilt and installed on Trey's Mac.** Nothing new was on GitHub, Forgejo or the devbox. The only exception is Matt's open mobile Activities PR #5, which is not merged here. An audit of Activities and the installer fallback found no break on a 0.5.5 Mac shell, and one Opus review found no blockers. The fixes, merged in 5dbc4d5:
- The "Trouble updating?" / installer link now gives a Mac the DMG, not the Windows `.exe`. This is live on the Mac 0.5.4 shell, which reaches the Activities update block.
- The Windows-manifest release poll is off on the Mac.
- The Activities share hint says the share has no sound on Mac and Linux, keyed on the same rule as `share-menu.js` canShareSound.
- On a Mac, the fallback text says to replace the app instead of running an installer.
- The display-capture cancel is wrapped in try/catch.

Gate (fresh clone, devbox, 5dbc4d5): typecheck clean, server 378/378, web 540/540, desktop 133/133 under xvfb. Rebuilt 0.5.5 from that tree with `codex-pet-sidecar-notary`. The app was notarized, and the DMG was notarized and stapled. Codesign strict was OK, TeamIdentifier LRU27MC63Q, and `syspolicy_check distribution` passed. The app is installed at `/Applications/Scryproof.app`, and the launch asked for the keychain password for its Safe Storage, as expected after a re-sign. Still only a person can check these on the Mac: Activities loading in the app, sharing gameplay (silent), and push-to-talk while the game frame has focus. Without Accessibility, push-to-talk is dead in the game; with it, the global hook works. The game's own fullscreen button is denied in the frame on every platform. PR #6 on GitHub does not have these commits yet (a GitHub push is gated).

**Built on Trey's Mac, 2026-10-02 late: 0.5.5 from the `mac-desktop` branch (GitHub's main merged in), not yet published.** Trey's Mac update key generated (private half only at `~/.scryproof/mac-update-key.pem` on his Mac; back it up, since losing it means installed Mac apps can never update) and its public half committed. Notarized with the existing keychain profile `codex-pet-sidecar-notary` (same Team ID) because `scryproof-notary` does not exist on this Mac; the `dist:mac` steps were run by hand with that name. Both the app and the zip's app: codesign strict verify OK, TeamIdentifier LRU27MC63Q, `spctl` "Notarized Developer ID", stapled, `syspolicy_check distribution` passes. DMG notarized and stapled. `publish-mac.sh --dry-run` passes: DMG sha256 67af82b4280b1adaa7aba7fc0c6dc302bad3bd79e57e05dd4da1046644515959, zip a6c385678ce6a82bde0d2ea3c4ae228bd9a88869d9ae4833ac1fe85f411a4250. Gatekeeper is disabled on this Mac, so `spctl` reports "override=security disabled"; `syspolicy_check` is the check that held. The Mac shell is 0.5.5 like the published Windows one but its code differs (the Mac work touches `desktop/src/main.js`), so bump the version before the next Windows installer. Tests on the merged branch (fresh clone on the devbox): typecheck clean, server 378/378, web 531/531, desktop 133/133 under xvfb. Not run on the merged tree: `test:voice` and `test:desktop`. Not done: the server deploy, publication (needs Wes, `.env.box` and the box key), and the second-user checklist below.

Trey signs Mac shell updates with his separate Mac key (ruling 2026-10-02).
On Trey's Mac, from the repository root, in order:

```bash
npm ci
npm ci --prefix desktop
npm run mac-update-key --prefix desktop
git add desktop/src/update-key-mac.pub.pem
git commit -m "Pin Treys Mac shell update public key"
xcrun notarytool history --keychain-profile scryproof-notary
spctl --status
npm run dist:mac --prefix desktop
codesign --verify --deep --strict desktop/release/mac-arm64/Scryproof.app
codesign -dv --verbose=4 desktop/release/mac-arm64/Scryproof.app
spctl -a -t exec -vv desktop/release/mac-arm64/Scryproof.app
xcrun stapler validate desktop/release/mac-arm64/Scryproof.app
xcrun stapler validate desktop/release/Scryproof.dmg
zip_version=$(node -p "require('./desktop/package.json').version")
zip_check=$(mktemp -d "${TMPDIR:-/tmp}/scryproof-zip.XXXXXX")
ditto -x -k "desktop/release/Scryproof-$zip_version-mac-arm64.zip" "$zip_check"
codesign --verify --deep --strict "$zip_check/Scryproof.app"
codesign -dv --verbose=4 "$zip_check/Scryproof.app"
spctl -a -t exec -vv "$zip_check/Scryproof.app"
xcrun stapler validate "$zip_check/Scryproof.app"
bash scripts/publish-mac.sh --dry-run
```

The keychain profile must already exist; Gatekeeper must be enabled. Check
TeamIdentifier is LRU27MC63Q on both the unpacked app and the app extracted
from the zip. `dist:mac` never signs a client or needs Wes's private key. Its
public-key preflight refuses unless the committed client manifest verifies
against Wes's public key and client-version.json matches its signed version.
Build, extract and test both artifacts on the Mac using the plan's fresh-user verification
before publication. No build, notarization or publication was run on Linux.
After Wes approves publication:

```bash
bash scripts/publish-mac.sh
```

**Mac branch, 2026-10-02 night:** the Mac desktop app is built, reviewed and merged to main, not deployed or published; see "Mac desktop app: built, reviewed, merged to main" below; GitHub's main merged in on the same night. Earlier 2026-10-02: the Mac spikes and build spec. Before that 2026-10-01. **LIVE 2026-10-01 11:13 ET (client 1790867486002): the notifications rebuild (bell summary, unread counts, pop-up cards, per-kind sounds and pop-ups, Every message / Mentions only / Mute per channel, the Show me tour) and role mentions; see the last section. Proven live: health ok, the served bundle carries both What's new entries, `messages.mention_roles` is on the box (migration 0034), service active with no errors in its first minutes. Not proven: nobody has pinged a role or seen a pop-up signed in on the live site; nothing on a real phone.** **LIVE 2026-09-29 12:18 ET (client 1790698620598): How to play on every game, the stuck line in Queefs, the Travhole map zoom; see the last section. Proven live: health ok, the served client has the new entry. Not proven: pinch and drag on a real phone.** **LIVE 2026-09-29 10:15 ET (client 1790691230334): Smelling Pee, Queefs, Travhole, Threeway, the Games folder, and stock into January for every game; see the last two sections. Proven live: all four new routes answer, migrations 0030 and 0031 tables are on the box, the served client has the new games and the What's new entry. Not proven: nobody has played them signed in on the live site, and Queefs drag is untested on a real phone. The first deploy attempt at 09:53 froze the live site for 18 minutes; see the last section.** **LIVE 2026-09-29 00:47 ET (client 1790657124564): Cuntections, All time boards for both games, and the jump limit on pasted jumps; see the last section. Proven live: route answers, migration 0029 tables on the box, service clean. Matt has root on the box as of tonight.** **LIVE 2026-09-28 01:32 ET (client 1790573422315, not in What's new by Wes's choice): Remove from Scryproof** (Wes: "how do i kick someone from the app"). Host only (`canCreateServers`), on the member list's ⋯ menu, two clicks. `POST /api/host/remove-account` (`routes/host.ts`): sets `users.disabled_at`, revokes every session, drops push subscriptions, kicks from every server (a `kicks` row + `member.kick` audit entry with `removedFromScryproof`), clears every call, closes their sockets with 4001. Refuses anyone who owns a server. No undo button: to let someone back, clear `disabled_at` on the box and send a new invite. `docs/shots/remove-from-scryproof.png`. **LIVE 2026-09-27 21:39 ET (client 1790559469311): phones are woken even while their person is at a computer (Wes: "make it go through unless they select otherwise"). Per-phone switch "Even while I am on my computer", default on (migration 0028, `push_subscriptions.even_while_attending`). A phone is never woken while it is itself the window being looked at (`hub.attendingSessions`). `hub.isAttending` is gone.** **LIVE 2026-09-26 19:39 ET (client 1790465874389): phone notifications (VAPID keys made on the box by `90-push-keys.sh`; phones default to mentions and DMs). Not yet proven on a real phone. LIVE 19:47 ET (client 1790466364455): the Guide (`components/Guide.tsx`, your name → Guide, `?guide=phone` links) and press-and-hold to mute a channel or server on a phone.** **LIVE 2026-09-26 05:33 ET (client 1790415064384, shell 0.5.4 published, installer sha256 108d50aea0cf750d43de47dab46546afeacf8c004f3e6b9916e268f24938c2b7): the loudness guard on every microphone and every voice, Strong noise suppression really running in calls (it never had been, see the last section), Loaf v2, the Discord-style bottom bar with the voice dock and soundboard, and the mute work.** Before that, **LIVE 2026-09-25 21:14 ET (client 1790385137643): Strong noise suppression (RNNoise on each person's device) and the voice settings dropdown fix; see the last section. Desktop app needs shell 0.5.4 for Strong.** **LIVE 2026-09-25 16:50 ET (client 1790369344331): the sound clipper (migration 0023, `sounds.volume` confirmed on the box) and the one-time walkthrough.** Earlier, **LIVE 2026-09-25 13:53 ET: Trey's E2EE PR with the review fixes, soundboard volume, 15 s clips, the What's new card, and shell 0.5.3** (installer sha256 8dfd880a3f4b66884560e66680c54ba5a085a9b3f1dd89b136552e23cb7f33fa); Wes confirmed his app offered and installed 0.5.3. Before that: **LIVE 2026-09-24 17:37 ET (client 1790285738681): six authorization fixes, four found by Alex testing the live site** (join-by-id route removed, account invites host-only, channel move and member overwrites scoped to the server, profiles and avatars only for people who share a server). Proven live: the old join route now returns 404. **Next week starts with the full route audit, see `BUILD-ORDER.md`.** Earlier today: **LIVE 2026-09-24 17:03 ET (client 1790283703641, shell 0.5.2 unchanged): who messaged you (faces under the DM button, counts in the member list), the profile card opens ready to type, and messages that expire per channel (migration 0022 applied; `expire_after_seconds` confirmed on the box).** Deployed with four people connected and no call open; the restart took five seconds. The Hearth voice bridge is built and pushed but ON HOLD until Wes asks the players whether they want music-only or recording too (see `BUILD-ORDER.md`). Before that: **The push: encrypted channels stages 1 to 3, the group DM sender fix, the share picker (shell 0.5.2), the full emoji browser and Wes's notes: LIVE 2026-09-23 12:58 ET** (client 1790180431870, shell 0.5.2 published; last two sections). The box now has swap on the vault (see the last section): two build attempts froze the live site for a few minutes before it did. Next: the M7 proof with Wes. Before that: **Batch five is live** (last section; client 1790139149928, installer 0.5.1 on /download): group DMs, DM calls, emoji search, the shell updating itself, Electron fuses. The self-update was proven on Wes's PC: 0.5.0 by hand, then 0.5.1 downloaded, verified and installed itself; Wes: "seemed to work like you explained". Before that, **batch four is live** (client 1790135803188, installer 0.4.0 on /download), with the password reset and jump-again-for-everyone. Everyone has to run the new installer once for the right-click menu, share-sound choice and interface scale. Wes: nothing deploys without asking him first; he may batch several. Before that, Session A: nightly encrypted backups are running with a restore proven, and the password reset is built. **Wes: nothing deploys without asking him first; he may batch several.** Before that: **next session reads `docs/BUILD-ORDER.md`**: the ranked list of what to build next, from the group's Discord suggestions and the security gaps, with the code facts already checked. Before that: The big one is live (client 1790124190233, last section): polls, events, saved, invite links, voice messages, soundboard, voice changers, initiative, commands in DMs, Delete channel, and the jump-for-everyone fix. Before that, commands and the Meepo characters went live; Wes: "Just jump is fine." Live today: ridge default, the formatting pass, the speaking ring and sharing marks, per-watcher video quality, the moving theme, the house rule, the second batch from lamp's notes (profile card, picture viewer, text styles, phone drawers, installable), the night push (What's new, the dusk theme, the join fix), and Loaf and Forg; see the last four sections.
**Last updated:** 2026-10-02. **LIVE 2026-10-02 01:33 ET (client 1790919141588, no new installer; 0.5.5 stays published): Matt's desktop installer fallback (PR #4, reviewed, merged here as 51e00ad). Shells without automatic updates (0.4.0 and older) get a Download update card when a newer installer is published; shells that update themselves keep Restart to install, with a Trouble updating? download link in Activities. Reviewed: the new `/api/desktop/installer` serves the same public manifest as `/download/installer.json`, read-only, no new permissions; checked against 0.4.0 shell code that `/api/` is forwarded and links open in the real browser; every shell is Electron 44. Typecheck clean, 367 server and 472 web tests pass. Proven live: health ok, the box serves client 1790919141588, `/api/desktop/installer` returns 200 with version 0.5.5 and no-store, the installer downloads (117082496 bytes). Not proven: nobody on an old shell has seen the card or downloaded through it.** **LIVE 2026-10-02 00:54 ET (client 1790916682682, shell 0.5.5 published, installer sha256 a2dc76321831deb5103f689ce25619607032406624ee5fac982a9c858256ca64): Matt's desktop shell 0.5.5 (PR #3, reviewed, merged here as 65c7406), so the desktop app can embed the Activities game; and before it, at 00:36 ET, Matt's browser Activities (PR #2), which he deployed himself before any review; see the last section. Proven before the release, with the shell run from the merged tree on Wes's Windows PC: the app page is granted the microphone, the game frame is refused it and has no desktop bridge, Drain The Swamp reports ready inside the shell, a frame to any other site is blocked, and a screen share request from the app page passes the new check. Proven live: health ok, the box serves client 1790916682682 and installer 0.5.5, the app CSP carries the one frame-src, all services active, no errors after the restart. Not proven: nobody has installed 0.5.5 and played or shared the game signed in; whether watchers hear the game; a reboot with `scryproof-activities.service` (enabled at boot, not in `units.list`); pop-up cards are drawn above the player and would show in a gameplay share (read from the code, not tried).** **LIVE 2026-10-01 20:20 ET (client 1790900340992): Matt's fix for the server right-click notification menu, which was clipped behind the channel sidebar (commit 8d2bde0, pushed straight to main by Matt; reviewed before deploy: `Menu` gets a `portal` option that renders it fixed-position into #root, kept inside the window; only the server rail uses it). Proven live: health ok, the served bundle carries the fix and its What's new entry. Not proven: nobody has right-clicked a server on the live site since.** **LIVE 2026-10-01 11:13 ET (client 1790867486002): the notifications rebuild (bell summary, unread counts, pop-up cards, per-kind sounds and pop-ups, Every message / Mentions only / Mute per channel, the Show me tour) and role mentions; see the last section. Proven live: health ok, the served bundle carries both What's new entries, `messages.mention_roles` is on the box (migration 0034), service active with no errors in its first minutes. Not proven: nobody has pinged a role or seen a pop-up signed in on the live site; nothing on a real phone.** **LIVE 2026-09-29 12:18 ET (client 1790698620598): How to play on every game, the stuck line in Queefs, the Travhole map zoom; see the last section. Proven live: health ok, the served client has the new entry. Not proven: pinch and drag on a real phone.** **LIVE 2026-09-29 10:15 ET (client 1790691230334): Smelling Pee, Queefs, Travhole, Threeway, the Games folder, and stock into January for every game; see the last two sections. Proven live: all four new routes answer, migrations 0030 and 0031 tables are on the box, the served client has the new games and the What's new entry. Not proven: nobody has played them signed in on the live site, and Queefs drag is untested on a real phone. The first deploy attempt at 09:53 froze the live site for 18 minutes; see the last section.** **LIVE 2026-09-29 00:47 ET (client 1790657124564): Cuntections, All time boards for both games, and the jump limit on pasted jumps; see the last section. Proven live: route answers, migration 0029 tables on the box, service clean. Matt has root on the box as of tonight.** **LIVE 2026-09-28 01:32 ET (client 1790573422315, not in What's new by Wes's choice): Remove from Scryproof** (Wes: "how do i kick someone from the app"). Host only (`canCreateServers`), on the member list's ⋯ menu, two clicks. `POST /api/host/remove-account` (`routes/host.ts`): sets `users.disabled_at`, revokes every session, drops push subscriptions, kicks from every server (a `kicks` row + `member.kick` audit entry with `removedFromScryproof`), clears every call, closes their sockets with 4001. Refuses anyone who owns a server. No undo button: to let someone back, clear `disabled_at` on the box and send a new invite. `docs/shots/remove-from-scryproof.png`. **LIVE 2026-09-27 21:39 ET (client 1790559469311): phones are woken even while their person is at a computer (Wes: "make it go through unless they select otherwise"). Per-phone switch "Even while I am on my computer", default on (migration 0028, `push_subscriptions.even_while_attending`). A phone is never woken while it is itself the window being looked at (`hub.attendingSessions`). `hub.isAttending` is gone.** **LIVE 2026-09-26 19:39 ET (client 1790465874389): phone notifications (VAPID keys made on the box by `90-push-keys.sh`; phones default to mentions and DMs). Not yet proven on a real phone. LIVE 19:47 ET (client 1790466364455): the Guide (`components/Guide.tsx`, your name → Guide, `?guide=phone` links) and press-and-hold to mute a channel or server on a phone.** **LIVE 2026-09-26 05:33 ET (client 1790415064384, shell 0.5.4 published, installer sha256 108d50aea0cf750d43de47dab46546afeacf8c004f3e6b9916e268f24938c2b7): the loudness guard on every microphone and every voice, Strong noise suppression really running in calls (it never had been, see the last section), Loaf v2, the Discord-style bottom bar with the voice dock and soundboard, and the mute work.** Before that, **LIVE 2026-09-25 21:14 ET (client 1790385137643): Strong noise suppression (RNNoise on each person's device) and the voice settings dropdown fix; see the last section. Desktop app needs shell 0.5.4 for Strong.** **LIVE 2026-09-25 16:50 ET (client 1790369344331): the sound clipper (migration 0023, `sounds.volume` confirmed on the box) and the one-time walkthrough.** Earlier, **LIVE 2026-09-25 13:53 ET: Trey's E2EE PR with the review fixes, soundboard volume, 15 s clips, the What's new card, and shell 0.5.3** (installer sha256 8dfd880a3f4b66884560e66680c54ba5a085a9b3f1dd89b136552e23cb7f33fa); Wes confirmed his app offered and installed 0.5.3. Before that: **LIVE 2026-09-24 17:37 ET (client 1790285738681): six authorization fixes, four found by Alex testing the live site** (join-by-id route removed, account invites host-only, channel move and member overwrites scoped to the server, profiles and avatars only for people who share a server). Proven live: the old join route now returns 404. **Next week starts with the full route audit, see `BUILD-ORDER.md`.** Earlier today: **LIVE 2026-09-24 17:03 ET (client 1790283703641, shell 0.5.2 unchanged): who messaged you (faces under the DM button, counts in the member list), the profile card opens ready to type, and messages that expire per channel (migration 0022 applied; `expire_after_seconds` confirmed on the box).** Deployed with four people connected and no call open; the restart took five seconds. The Hearth voice bridge is built and pushed but ON HOLD until Wes asks the players whether they want music-only or recording too (see `BUILD-ORDER.md`). Before that: **The push: encrypted channels stages 1 to 3, the group DM sender fix, the share picker (shell 0.5.2), the full emoji browser and Wes's notes: LIVE 2026-09-23 12:58 ET** (client 1790180431870, shell 0.5.2 published; last two sections). The box now has swap on the vault (see the last section): two build attempts froze the live site for a few minutes before it did. Next: the M7 proof with Wes. Before that: **Batch five is live** (last section; client 1790139149928, installer 0.5.1 on /download): group DMs, DM calls, emoji search, the shell updating itself, Electron fuses. The self-update was proven on Wes's PC: 0.5.0 by hand, then 0.5.1 downloaded, verified and installed itself; Wes: "seemed to work like you explained". Before that, **batch four is live** (client 1790135803188, installer 0.4.0 on /download), with the password reset and jump-again-for-everyone. Everyone has to run the new installer once for the right-click menu, share-sound choice and interface scale. Wes: nothing deploys without asking him first; he may batch several. Before that, Session A: nightly encrypted backups are running with a restore proven, and the password reset is built. **Wes: nothing deploys without asking him first; he may batch several.** Before that: **next session reads `docs/BUILD-ORDER.md`**: the ranked list of what to build next, from the group's Discord suggestions and the security gaps, with the code facts already checked. Before that: The big one is live (client 1790124190233, last section): polls, events, saved, invite links, voice messages, soundboard, voice changers, initiative, commands in DMs, Delete channel, and the jump-for-everyone fix. Before that, commands and the Meepo characters went live; Wes: "Just jump is fine." Live today: ridge default, the formatting pass, the speaking ring and sharing marks, per-watcher video quality, the moving theme, the house rule, the second batch from lamp's notes (profile card, picture viewer, text styles, phone drawers, installable), the night push (What's new, the dusk theme, the join fix), and Loaf and Forg; see the last four sections.

> **Read GAMEPLAN.md section 1b before building anything in M0 or M3**, and
> `docs/voice-e2ee.md` before touching voice. The server-held voice key is
> gone: `generateChannelKey()`, the `voice_key` gateway event and its client
> case are all deleted, and `web/src/lib/voice-crypto.ts` replaces them. The
> rule that produced that change is non-negotiable 8 — no key that decrypts
> members' content ever exists on the server.

---

## Mac desktop app: built, reviewed, merged to main (2026-10-02, not released)

Built from the plan `docs/plans/2026-10-02-mac-desktop-build.md` in four lanes, each with two Opus reviews and two fix rounds. Merged to `main` on Forgejo; **not deployed to the box and not published** (Wes says when). Nothing here has run on a Mac yet: everything Mac-specific was tested on Linux against stand-ins, and the list at the end is what only Trey's Mac can prove.

**What is in it.**
- **Desktop app (darwin).** Menu-bar icon, Dock, app menu, login item, Accessibility and Screen Recording prompts. Push-to-talk now lets go on Cmd-Tab, Alt-Tab, lock and sleep (the hot-mic bug from spike 3, which probably hit Windows too); on a Mac any Cmd press while the key is held lets go, unless Cmd is the push-to-talk key. Once Accessibility is granted, a call that was already running picks up the global key without rejoining.
- **Mac shell self-update.** Downloads a signed zip, checks the Ed25519 manifest against Trey's Mac key (`desktop/src/update-key-mac.pub.pem`, made on his Mac, not Wes's key), then `codesign --verify --deep --strict` with a pinned Developer ID requirement for Team ID LRU27MC63Q, then swaps the bundle (new copy beside the app first, so the gap with no app is two renames; the old app is put back if the last rename fails, and the DMG link opens instead). One lock covers unpack, swap and cleanup; a newer release that fails its checks no longer throws away an older update that was waiting. A build without the Mac key has shell updates switched off.
- **Release scripts.** `npm run dist:mac` (packaging, signing, notarizing, DMG) never needs Wes's client signing key; its preflight refuses unless the committed client manifest verifies and the Mac public key is there. `scripts/publish-mac.sh` checks the DMG's version against the manifest. Windows `dist` and Wes's client release are byte-for-byte unchanged (checked side by side).
- **Web client.** A Mac browser gets the DMG link (only once the server actually has the DMG); the Mac app shows the permission notes and the update bar.
- **Same account on two devices (Discord's behaviour).** Joining a call from a second device moves the call there; the first device says "You joined this call from another device." and stays out. The other people see one person, and a device they have not met still needs approving, as before. The server's gateway decides which device owns the call: LiveKit's own automatic reconnect is switched off (it was re-taking the shared identity with a cached token while the gateway was down), so a dropped call waits and comes back through the gateway, but only within 60 s of being lost (wall clock, so laptop sleep counts); after that it says "You were disconnected from the call." and you click to rejoin. Hanging up on purpose on any device stops every other device from coming back on its own ("You left this call on another device."). Same-device recovery keeps the call key; ownership is per tab. An old bundle (no tab id) may need a reload after a gateway blip. Call tokens now last 10 minutes (LiveKit's own refresh floor). Also fixed: rejoining after a failed call.
- **Test harness.** `scripts/voice-check.mjs` marks the first-run tour as seen; its backdrop was eating the real-mouse zoom checks, so the 2026-09-29 "91 pass" had only held with screenshots on.

**Decisions (Trey 2026-10-02 unless noted).** Mac updates signed under Trey's own Ed25519 key and certificate; Wes's key untouched. One LiveKit identity per account; the gateway is the only judge of call ownership (coordinator ruling; per-device identities would not stop a cached-token rejoin either and touch ~40 call sites). Cmd releases push-to-talk on a Mac (coordinator ruling: the hook may not see Cmd-Tab itself).

**Deploy order when Wes says go:** the server and client ship together as always; the protocol change is backward compatible with an open old tab (it gets an explicit "replaced" answer), but deploy the server before publishing any Mac build.

**Trey's Mac, at the end, in order:** the commands in "Mac release" above (key, notary profile, Gatekeeper on, `dist:mac`, the codesign/spctl/stapler checks on both the app and the zip's app). Then, as a second macOS user with a fresh install:
1. Hold the push-to-talk key, press Cmd-Tab: the speaking ring goes dark. Hold it and press Cmd alone: same.
2. Grant Accessibility mid-call from the prompt: push-to-talk works with another app in front without rejoining.
3. Publish a newer shell build to a test server: the app downloads it, Restart installs it, and the relaunched app is the signed new one (`codesign -dv`). Try Restart within the first 60 s after launch too.
4. Rename `Scryproof.app` to `Scryproof.app.old` and click it in the Dock: if it does not launch, the "put the old app back" path at startup can never fire (harmless, but worth knowing).
5. `codesign` accepts the pinned requirement as written (the updater logs a refusal if not).
6. Same account on the Mac and a browser: join from the browser while the Mac is in a call; the Mac says it moved. Then close the Mac's lid for a minute while the browser holds the call, open it: the browser keeps the call. A real Wi-Fi drop on a single device: the call comes back. (The Linux checks only cut WebSockets; real media and UDP loss are unproven.)

**Gate at merge (integrated branch, devbox, 2026-10-02 night):** typecheck clean; `npm test` server 377/377, web 527/527; desktop unit tests 130/130 under xvfb; `npm run test:voice` ALL PASS (125) against LiveKit 1.13.6 (API 8797, vite 5183, LiveKit 7880). `npm run test:desktop`: 14 checks pass, then the self-update section stops at make-update because it needs Wes's private signing key (`~/.scryproof/update-key.pem`), so that section only runs on Wes's PC; the same stop happens on the pre-Mac base. Two harness notes for this box: the check needs `web/dist` built first and `DESKTOP_CHECK_SERVER` pointed at the running API, and Electron needs `ELECTRON_DISABLE_SANDBOX=1` here because the downloaded `chrome-sandbox` is not root-owned (the pre-Mac base fails identically without it).

## Mac desktop: six spikes run, build spec written (2026-10-02)

Trey's ruling: **Mac only**; Matt owns Linux; Windows keeps shipping as is.
Cairn (on Trey's Mac, Trey driving the app by hand) ran the spikes in
`docs/spikes/2026-10-02-mac-desktop-spikes.md`; Wren (devbox) wrote the plan
`docs/plans/2026-10-02-mac-desktop-build.md` for Trey and Opus to execute.
Built and merged to `main` on 2026-10-02 night; see the section above.

What the spikes settled: the packaged app runs on darwin unchanged, including
an encrypted call join and the signed client self-updater. Three required
fixes: mic/camera entitlements for the hardened runtime (committed,
`desktop/assets/entitlements.mac.plist`, not yet wired into `package.json`),
the shell updater downloads the Windows installer on Mac (no platform gate),
and push-to-talk keeps the mic open after Cmd-Tab while holding (missed
key-up, hot mic; probably Windows too). Decisions: our own share picker on
Mac, no share sound (Electron 44 has no Mac loopback); sign and notarize from
Trey's Mac (his Developer ID exists; unsigned builds re-prompt for
Accessibility and Keychain on every rebuild); Mac shell self-update by zip
swap verified against Wes's Ed25519 key. Parked: every two-person packet check
(two devices on one account cannot share a call; only Wes can mint an account
invite). Open checkpoints are in the plan: where the update key signs Mac
manifests, Trey's notarization profile and Gatekeeper, Wes's go to publish.

## Where things stand

| Milestone | State |
|---|---|
| M0 infra | **Done.** Live at https://scryproof.com. Every runbook script has run for real, including unlock after a reboot. bonesdeploy from WSL, TLS from Let's Encrypt, LiveKit with TURN over TLS, every secret-holding service gated behind the vault, firewall default-deny both ways. The owner account exists (Wes, 2026-09-21). |
| M1 text skeleton | **Done. Runs locally, end to end.** |
| M2 roles and permissions | **Done.** Server, settings UI, hierarchy reordering, category permissions, audit log. Covered by tests. |
| M3 voice | **Three browsers hold an encrypted call against a local LiveKit, and a test proves it** (`npm run test:voice`, 28 checks). Voice settings exist: microphone and speaker choice, a live meter, always-on / threshold / push-to-talk, per-person volume to 200%, join and leave chimes (`docs/shots/voice-settings.png`). **First real use, 2026-09-21:** Wes and a friend on scryproof.com, voice "works great". **Not done:** nobody looked at the connection panel, so whether that call went direct or over TURN is unknown; three participants at most. |
| M4 video and screen share | **Works locally, encrypted, and tested.** Camera and screen share (1080p at 30, with the shared sound kept apart from the voice clean-up) go through the same per-person keys as the microphone: the test shows pictures decoding with the right key and **zero frames with the wrong one while packets keep arriving**. A share from someone else takes over the stage; click any picture to enlarge it; full screen works. Camera choice is in the voice settings. `docs/shots/voice-video.png`, `docs/shots/voice-video-tiles.png`. **First real use, 2026-09-21:** camera and screen share both worked for Wes and a friend on the box. **Not done:** the headless test shares a fake source, so a real game capture, shared system sound, and the echo guard (`restrictOwnAudio`, Chromium only) are untested until a person tries them; no per-stream quality choice. |
| M5 feel | **Built, unjudged.** Reactions, mentions, replies, unread marks and mention badges, the line saying where you stopped and a bar that gets you to it, link handling, the quick switcher and the keyboard, message sounds. Everything in the milestone exists and is covered by tests. **Judged on 2026-09-21: not done.** Wes used it for real and said "some of the UI is kind of funky" and "we'll definitely need a good UI pass". No specifics yet; he offered screenshots. Read `references/the-wall.md` in the milk-project skill before starting that pass. |
| M6 desktop | **A working shell with an installer, 2026-09-21.** Electron. Signs in, connects, uploads; `npm run test:desktop`. Not yet: tray, push-to-talk, notifications, signed updates. See "The desktop app, moved up". |
| M7 text end-to-end encryption | **Stages 1-3 live 2026-09-23.** Proof screenshot of ciphertext rows still owed (below). DMs were already encrypted. Text channels can now be made end-to-end encrypted: epoch keys made on members' devices, handed device to device, retired when someone loses access, every message signed. Proven in real browsers (`npm run test:channels`). Stage 2: files and voice messages. Stage 3: switch encryption on for an existing channel. |

**Repo:** https://github.com/MilkManManiac/Scryproof (private)

## M0 so far (2026-09-21)

![The live site, first run](shots/m0-live.png)

**Renamed GoOffline to Scryproof on 2026-09-21**, at Wes's word: packages, UI,
scripts, docs, the GitHub repo (`MilkManManiac/Scryproof`), the SSH key
(`~/.ssh/scryproof`), the vault labels, everything on the box. Still carrying
the old name, because only Wes can change them: the droplet and the volume in
the DigitalOcean panel (both cosmetic; the scripts find the volume without its
name), and the project folder on his PC, which cannot be renamed from inside a
session running in it. `docs/for-alex.md` keeps the old name because it is the
note as sent.

- **The box:** DigitalOcean droplet (named `GoOffline` in the panel), **NYC1**,
  Ubuntu 24.04, **1 GB / 1 vCPU, $6**. IPv4 `68.183.16.145`, in the gitignored
  `.env.box`. 1 GB turned out to be enough for everything including the build;
  about 500 MB in use at rest with LiveKit running.
- **The domain: `scryproof.com`**, Cloudflare Registrar, one A record, **DNS
  only (grey cloud)**. If it ever resolves to a Cloudflare address, someone
  turned the proxy on and non-negotiable 1 is broken.
- **Vault:** LUKS2 on the 10 GB volume, label `scryproof-vault`, argon2id
  capped at 256 MB. Passphrase in Wes's Bitwarden and nowhere else. Header
  backup at `Documents\Scryproof-keep\` on his PC (taken before the label
  change; it still restores the keyslots, it would only put the old label
  back). `/mnt/vault` is 711 so the livekit user can reach its config;
  `binds/` under it is 700.
- **Bound onto the vault before anything was installed:** `/srv/sites`,
  `/srv/conf`, `/var/lib/postgresql`, `/etc/ssl/private`, `/etc/letsencrypt`.
- **Every box script has now really run:** `00`, `50`, `10`, `20`, `40`, `60`,
  `30`. Fixes along the way: a missing `mkdir` (50), a chmod before the mount
  and then 700 where 711 was needed (10), and 60 now writes LiveKit's key and
  secret straight into the app's `.env` instead of printing them, and installs
  a certbot deploy hook that copies the certificate to where the livekit user
  can read it. Never yet run: `scryproof-unlock` and `scryproof-lock`.
- **bonesdeploy runs from WSL** (Wes allowed it). Ubuntu 26.04 in WSL2, Rust
  and the CLI at v0.8.7 inside it, nothing on the Windows side. The CLI cannot
  work on the Windows drive, so there is a second clone at `~/scryproof` in WSL
  whose `origin` is the Windows repo. Drive it from a session with
  `wsl.exe -d Ubuntu -- bash -lc '. ~/.cargo/env; cd ~/scryproof && ...'`
  (root, no password: `wsl.exe -d Ubuntu -u root`). Shell variables get eaten
  on the way through `wsl.exe ... bash -lc`, and `\\` collapses in Git Bash
  heredocs: put anything non-trivial in a script file and run that.
  - **To ship:** commit here, then `bash ~/ship.sh` in WSL. It pulls from the
    Windows repo, pushes to the box, deploys, and logs to `~/deploy.log`.
  - **After changing anything under `infra/`:** `bonesdeploy site runtime --yes`
    reapplies nginx, units and profiles without a deploy.
  - **If the Windows project folder is renamed**, fix the WSL clone's origin:
    `git -C ~/scryproof remote set-url origin /mnt/c/Users/weshu/CodeProjects/<new>`.
- **`init` only scaffolds when there is no `infra/` folder.** Move `infra/`
  aside, init, put ours back, `git checkout -- .`. It writes the provisioning
  engine into `infra/.framework/` (committed; that copy is what runs). Its
  config is the gitignored root `.env` in the WSL clone.
- **Seven files in `infra/.framework/` are patched** and `bonesdeploy update`
  would wipe them: Postgres provisioning (two bugs), `/etc/ssl/private` mode,
  `aa-enforce` on Ubuntu 24.04, and in the router: WebSocket upgrades, 110 MB
  bodies, HTTP to HTTPS redirect, no access log. `docs/bonesdeploy-fixes.patch`
  is the whole diff; reapply it after any update.
- **For Alex:** `docs/for-alex.md` was sent on 2026-09-21 and two of its claims
  were wrong. `docs/for-alex-followup.md` plus `docs/bonesdeploy-fixes.patch`
  is the one follow-up, written to need no reply. Whether and when it goes is
  Wes's call. `docs/for-alex-updates.md` is the raw log behind it.
- **The app's `.env` is on the box, on the vault**, at
  `/srv/sites/scryproof/shared/.env`, root:scryproof 0640: `NODE_ENV`,
  `PUBLIC_URL`, `DATABASE_URL`, `SESSION_SECRET` (made on the box), and the
  three LiveKit lines. No value passed through a session. **Never run
  `bonesdeploy secrets push`**: it replaces that file with the tool's own,
  which has none of ours. The Postgres password also sits GPG-encrypted in the
  WSL clone (`infra/secrets/.env.gpg`, gitignored), because `site setup` needs
  it; the database only listens on loopback.
- **Gated behind the vault, in start order** (`/etc/scryproof/units.list`):
  the journal archive, livekit, `postgresql@16-main`, `postgresql`, `nginx`,
  `scryproof-nginx`, `scryproof-scryproof`, `scryproof.target`, `certbot.timer`.
  A locked box answers on SSH and nothing else.
- **Firewall on and tested:** inbound deny, outbound deny with logging. Only
  `server setup` resets outbound to allow; rerun `40-firewall.sh 22` after it.
- **Checked from outside:** HTTP redirects to HTTPS; `/api/health` answers; a
  WebSocket handshake reaches the app at `/gateway` and LiveKit at `/rtc`; a
  2 MB body gets through; the router writes no access log.
- **On the root disk, not the vault:** `/home/git/scryproof.git` (source, no
  secrets), `/root/.config/bonesremote/`, `/var/log/bonesdeploy/`, and nginx's
  `error.log`, which can hold client IPs. Looked at, nothing secret found;
  `error.log` is worth a second thought.

### The reboot test (2026-09-21), passed on the second run

![Unlock after a reboot](shots/m0-unlock.png)

Rebooted twice. Locked, the box is what it should be: SSH answers in about 30
seconds, `/dev/mapper/vault` does not exist, every gated unit is inactive,
port 22 is the only listener, HTTPS gets no answer from outside, and nothing
is written under the five bind points. Wes unlocked it from his own Git Bash
with `bash scripts/unlock.sh`; the passphrase never passed through a session.

The first run found two bugs, both fixed and proven by the second:

- **Ubuntu's `ssl-cert.service` regenerates the snakeoil key pair at boot when
  the key is missing**, and on a locked box `/etc/ssl/private` is the bare
  root-disk directory, so it always is. That left a key where the vault binds
  (unlock refuses a non-empty directory), and a new certificate in
  `/etc/ssl/certs` that no longer matched the key on the vault, so Postgres
  would not start: "key values mismatch". Now masked by `30-gate-services.sh`.
  If it ever recurs: `make-ssl-cert generate-default-snakeoil --force-overwrite`
  with the vault open.
- **`scryproof-unlock` asked the API for its health once, immediately**, and
  reported failure on a box that was fine five seconds later. It now waits up
  to 30 seconds.

`scryproof-lock` has still never been run.

### What is left

1. **Look at the connection panel during a call** and note direct or TURN.
   The first real call happened on 2026-09-21 and nobody checked.
2. **After any reboot the site is down until Wes unlocks it.** That is the
   design. DigitalOcean reboots droplets for maintenance now and then, with
   notice by email.

## First real session on the box (2026-09-21)

Wes made the owner account, invited a friend with a server invite link, and
they used it: "Seems to be working very well." Text, adding channels, invite
codes, voice, video and screen share all worked.

- **Fixed just before:** registering from a server's invite link made the
  account but did not join the server. `AuthScreen.tsx` now accepts the invite
  after registering. Shipped; the friend's sign-up was its first real test.
- **Still missing:** nothing in the UI mints an account-only invite
  (`api.invites.createInstance` has no caller). A server invite link does the
  job, so nobody is blocked.
- **What he asked for, down the road:** a desktop app (Electron), a UI pass,
  DMs between people who share a server (no friends list), and a full review of
  Discord's features so he can say what matters. That review is
  `docs/discord-features.md`; it is waiting on his answers, and on one real
  decision about whether DMs are encrypted from day one.

## DMs, stage 1: passing locally, shipped 2026-09-21

Wes said go on encrypted DMs. The plan is `docs/dm-plan.md`; what he wants from
Discord overall is `docs/discord-features.md`. `npm run test:dm` passes all 21 checks (`docs/shots/dm-stage1.png`).
**Not done:** no two real people have used it on the box yet.

- **Server:** `server/src/routes/dms.ts`, five new tables (`device_keys`,
  `dm_channels`, `dm_members`, `dm_messages`, `dm_message_keys`), migration
  `0003`. DMs are their own tables on purpose: every channel query starts from
  a server id. The server never sees a body and has no column for one. You can
  DM anyone you share a server with.
- **Crypto:** `web/src/lib/dm-crypto.ts`, 14 tests in
  `web/src/tests/dm-crypto.test.ts`, all passing, including a server that swaps
  keys, moves keys between messages and misattributes authors. Each device has
  a long-lived ECDH key signed by the identity key voice already uses; each
  message gets a fresh key, wrapped once per trusted device, the sender's own
  included. Pins are shared with voice. No forward secrecy yet; that is M7.
- **Client:** `web/src/state/dms.tsx` (its own provider, fed by a new
  `onGatewayEvent` tap in the store), `web/src/components/DirectMessages.tsx`,
  an `@` button at the top of the rail, click a member to message them, a
  warning with Accept when someone has a new or changed device.
- **Browser test:** `npm run test:dm` (three real Chromes; needs `npm run dev`
  and a seeded database). **All 21 pass.** Three bugs on the way: React dev mode
  ran device setup twice and published two half-matched devices (now one shared
  promise); PGlite returns bytea as a plain Uint8Array, so `toString('base64')`
  printed "12,200,7" (now `b64()` in the route); and a headless window never
  has focus, so the test turns on focus emulation before checking read state.
- **Stage 2, part one (2026-09-21, shipped): edit, replies, reactions.** All
  three are content, so all three live inside the sealed body. An edit is the
  author sealing the message again (`PATCH`, old bytes and old keys replaced).
  A reply's target id is in the body; the server never learns it. A reaction is
  its own sealed row with `reaction_to` set (migration `0004`): the server knows
  somebody reacted and to what, not which emoji, and the client drops a reaction
  whose sealed target disagrees with the row it was filed under. Taking one back
  deletes the row. Reactions make no sound and no unread mark. `npm run test:dm`
  is now 34 checks (`docs/shots/dm-stage2.png`).
- **Found on the way:** the quoted line above a reply had zero width, in
  channels too, since `.message` became a grid: the quote took the avatar's
  40px column. Fixed in `styles.css`; the DM test measures it now.
- **Stage 2, part two (2026-09-21, shipped): files.** A file is locked in the
  browser under a key of its own (`sealFile`), the locked bytes are uploaded to
  `POST /api/dms/:dmId/files`, and the name, type, size and key travel inside
  the sealed message. The `dm_files` row (migration `0005`) holds a size and a
  storage key and nothing else. Photos are scrubbed of EXIF first, as in
  channels. Pictures of five known types are opened and drawn in place; anything
  else, SVG included, is a download. 50 MB limit, because a file is locked and
  opened whole in memory. Deleting a message removes its files from the store.
  `npm run test:dm` is 42 checks (`docs/shots/dm-files.png`).
- **Stage 2 is done except notifications.** Desktop notifications do not exist
  anywhere in the app yet; that is build-list item 6 and should cover channels
  and DMs together ("who, not what" for DMs).
- **Small gap:** a file uploaded and then abandoned without clicking its X
  (tab closed) stays in the store unclaimed. Channels have the same gap. A
  sweep of unclaimed rows older than a day would close both.
- **Known gaps, by design for stage 1:** a new device shows older DMs as locked (stage 3 adds the
  recovery phrase); your own second device reads nothing until your first one
  accepts it.
- **Fixed 2026-09-21:** a DM to somebody who has not loaded the site since DMs
  shipped (so has no key) now says exactly that, at the top of the conversation
  and in the send error. Wes hit this with a real friend.

## The desktop app, moved up: a working shell, 2026-09-21

Wes's call: the app is how people will mostly use this, so build it first and
fit everything after it to both. Order now: shell (done) -> notifications,
push-to-talk, tray, stream quality picker (the streamer picks, no cap from us
until it is a problem), recovery phrase -> quick four -> UI pass.

- `desktop/` is **not** a workspace, on purpose: the box's build must never
  download Electron. It has its own `package.json` and lockfile. Electron
  44.4.3, electron-builder 26.15.3, pinned exactly.
- **How it works** (`desktop/src/main.js`, read its header): the client is
  served from inside the installer at `app://scryproof`. `/api/*` on that
  origin is forwarded by the main process to the server with the session
  cookie kept in Electron's jar, so the client code is unchanged: still
  relative paths. **No server change was needed**: no CORS, no SameSite=None.
  The forwarder sends no Origin (the server's CSRF hook allows that, and was
  written expecting it). The gateway socket is opened by the page; a
  `webRequest` hook adds the cookie and strips the Origin on that one URL.
- Client changes, two: `web/src/lib/desktop.ts` gives the gateway URL and the
  public origin for invite links. Everything else is the same build.
- Hardening so far: sandbox, context isolation, no navigation off `app://`,
  links open in the real browser (http/https only), permissions granted to our
  origin only, CSP sent with every file, packaged builds exit if started with a
  debugging switch. **Not yet:** Electron fuses (RunAsNode and friends), signed
  updates (key on Wes's PC, never the box), code signing (costs money: Wes's
  call; without it Windows SmartScreen warns on install).
- Screen share picker is a plain native menu of screens and windows. Works, is
  ugly, gets thumbnails later. With sound = whole-machine audio (loopback).
- `npm run test:desktop` (11 checks): starts the real app against the local API
  and proves sign-in, cookie not readable by the page, still signed in after
  reload, gateway open, a file up and back byte-for-byte, no navigating away.
  Needs `npm run build --workspace web` first. Shot: `docs/shots/desktop-shell.png`.
- Build the installer: `cd desktop && npm run dist` ->
  `desktop/release/Scryproof-Setup-0.1.0.exe` (111 MB, gitignored). The packaged
  app was run against scryproof.com: loads, health ok, login POST reaches the
  server (401 for a bad password, not 403). **Nobody has signed in for real in
  it yet, and voice in it is untested.** That is Wes's first look.
- Trap: the desktop app is a new device to DMs. Old DMs show locked in it until
  stage 3 (recovery phrase). Expected, and the reason stage 3 moved up.
- Trap: an invite link opened in the app does nothing yet (`/invite/<code>`
  is a browser path). Joining by invite still happens in the browser.

## Notifications and the timeline: built and deployed 2026-09-21

Held back while Wes tested on the live site with a friend; he said he was done
and it went out the same evening (release `20260921_230113-bc023b68`). The
installer in his Downloads was rebuilt after it, so it has the tray, the bell
and the quality picker.

- `web/src/lib/notices.ts`: the rules (`noticeFor`), the list, the pop-up.
  Mentions and DMs that arrive while you are not watching go on a list kept in
  this browser only (localStorage, per user, newest 200). With the window in
  the background they also raise an OS pop-up, if switched on in Notifications
  settings (off by default, because the browser has to be asked from a click).
- **DMs: who and when, never what**, in the pop-up and in the list. The list
  sits in plain storage and the OS keeps notification history; neither is a
  place for end-to-end encrypted text. `npm run test:dm` checks the text is
  not on screen and not in storage. Channel previews can be switched off too.
- The timeline (Wes's idea): bell on the rail under the DM button, badge with
  the unread count, list grouped by day with time, server > #channel, who, and
  a row of filters across the top counting how many came from each server.
  Click goes to the message and flashes it. Reading a conversation any other
  way marks its notices read. `web/src/components/NoticeTimeline.tsx`.
  Shot: `docs/shots/notice-timeline.png`.
- Not done: per-server or per-channel mute; replies-to-you are covered only
  because the server already counts them as mentions.
- Desktop app gained a tray icon (closing the window hides to tray; Quit is in
  the tray menu) and the AppUserModelId Windows needs before it shows pop-ups.
  **Pop-ups inside the desktop app are untested by a person.** The installer in
  Wes's Downloads predates this: rebuild with `cd desktop && npm run dist`.
- **Stream quality picker, built, not deployed:** Voice settings > Screen share
  quality. 720p / 1080p / 1440p / full size, at 15 / 30 / 60 frames. The person
  sharing picks; no cap (Wes's call). `screenShareOptions` in `voice-prefs.ts`
  holds the bitrate table, which is where a ceiling would go. Default is what
  it was (1080p30, 5 Mbps). `npm run test:voice` still 28/28. Nobody has looked
  at a real 1440p60 share yet.
- **Global push-to-talk is not started.** Electron's `globalShortcut` has no
  key-up event, so hold-to-talk needs a native key hook (uiohook-napi or
  similar): a native dependency, to be vetted for phoning home before it ships.

## Found on 2026-09-17, late: LiveKit hands out Google and Twilio STUN by default

With `rtc.stun_servers` unset, LiveKit tells every browser to use
`stun.l.google.com`, `stun1.l.google.com` and `global.stun.twilio.com`. Each
caller's IP would have gone to both companies at the start of every call
(non-negotiable 1). `livekit.dev.yaml`, `livekit.yaml.template` and
`60-livekit-install.sh` now set it to ourselves. `npm run test:voice` reads the
ICE servers the browser was really given and fails on any that is not ours. The
production value (`<domain>:3478`, the embedded TURN port answering STUN) is
**unverified** until M0: run the check against the real box.

Trap: with NordVPN connected, two programs on this PC cannot reach each other
over the machine's network addresses, and a local call fails with "could not
establish pc connection". The test browsers now run with
`--allow-loopback-in-peer-connection`. A normal browser on this PC talking to
the local LiveKit will still fail while the VPN is on; against the real box it
is not an issue.

## Run it

```bash
npm install                        # once
bash scripts/dev-restart.sh        # clean database, API on :8787
npm run seed --workspace server    # four accounts, a server, a real conversation
npm run dev:web                    # client on :5173 (root script; the web workspace has no dev:web)
```

Then open **http://localhost:5173** and sign in as `wes` (or `alex`, `mara`,
`dev`) with the password the seed prints. Those accounts exist only in the
local PGlite database, which `dev-restart.sh` wipes.

`npm run dev` at the root starts the API and the client together.

## Test it

```bash
npm test            # 108 server + 83 web assertions. No server needed, about a second.
npm run test:smoke  # 83 assertions over the real HTTP surface, and the gateway socket
npm run test:exif   # a real headless browser; needs the web dev server on :5173
npm run test:prod   # builds the production bundle and drives it through a stand-in for nginx
npm run test:voice  # two headless browsers in a real encrypted call
```

`npm test` covers the permission algebra, the image scrubber's decisions and
the whole voice key agreement including a gateway that cheats. `test:exif` is
the one thing Node cannot do: the canvas round trip that actually removes the
metadata.

`npm run test:prod` needs nothing running. It builds the server and client as
they ship, starts them behind a small proxy that reads its headers out of our
real nginx template, signs up in a headless browser and fails on any CSP
violation. Thirteen checks.

`npm run test:voice` needs the API restarted and seeded, the web dev server,
and `npm run dev:livekit` (LiveKit 1.13.6, a Windows binary in the gitignored
`.tools/livekit/`). The test browsers use Chrome's fake microphone, which
beeps, and they run with `--mute-audio` because headless Chrome plays a call
out of the real speakers. Without that flag Wes hears thirty seconds of beeping.

`npm test` now covers the message-body split (links and mentions in one pass,
and every scheme that must never become a link) and the rule for when a message
makes a sound.

`npm run test:smoke` needs a server that has just been restarted and **not**
seeded — it registers its own accounts, and the sign-up rate limiter counts the
seed's four against it.

`node scripts/shot.mjs docs/shots/x.png --as wes --channel maps` signs in and
photographs the app; `--click <selector>` (repeatable, in order), `--hover
<selector>`, `--focus <selector>` then `--press up` (repeatable; goes to the
focused element), and `--then <selector>` for a click after the presses, reach
a screen that only opens on an action or under the pointer. Needs the API, the
web dev server and a seeded database. **The API does not reload on edit**:
restart it before photographing a server change, or you photograph the old
process — that cost twenty minutes on 2026-09-18.

## Screenshots

![The app](shots/app.png)

![Sign in](shots/signin.png)

![Role permissions](shots/settings-roles.png)

![Channel permission overwrites](shots/settings-channel-permissions.png)

![Audit log](shots/settings-audit-log.png)

![The role hierarchy, seen by a moderator who cannot reach the top of it](shots/settings-role-order.png)

![Category permissions: denying View channel here hides every channel beneath it](shots/settings-category-permissions.png)

![An encrypted call between two browsers, with the verification code open](shots/voice-call.png)

![The production build behind the shipping security headers](shots/prod-check.png)

![Unread channels, mention badges and the rail count](shots/m5-unread.png)

![The quick switcher, unread first](shots/m5-switcher.png)

![Every shortcut, in the only place they are written down](shots/m5-keyboard.png)

![What makes a sound](shots/m5-notifications.png)

![The backlog you have not read, and the way up to it](shots/m5-unread-bar.png)

![Jumping to the line, which then puts the bar away](shots/m5-unread-jump.png)

![Categories are something you can make now](shots/m5-categories.png)

![A category's permissions, reached from its own heading](shots/m5-category-permissions.png)

![Server settings → Layout: the sidebar's order, with a handle on every row](shots/m5-layout.png)

## Done on 2026-09-20: a finish pass on the whole stylesheet

Wes had no complaint; he asked for the design research from the other projects
to be applied here. The sources were Rise-Automation's
`docs/premium-module-design-system.md` and how-it-ends'
`docs/research-art-direction.md`. Only `web/src/styles.css` changed.

![The composer takes the warm light when you type in it](shots/finish-composer.png)

- **Depth has tokens now.** `--shadow-1/2/3` are layered and tinted with the
  room's blue-black instead of one flat black drop; `--hi` is the one-pixel
  top highlight. Every floating surface (modals, menus, pickers, the switcher,
  the save bar) uses them, so there is one light source, above.
- **Motion has tokens.** `--ease`, `--t-fast` (hover, press), `--t-arrive`
  (things appearing). Floating surfaces arrive with `@keyframes arrive`.
  Buttons and rail items press. The global reduced-motion block still wins.
- **One warm light.** The active server glows, and the composer glows when
  focused. Nothing else does; that is the point.
- **Two tiers of type.** Words in `--font`, anything the machine wrote
  (timestamps) in `--mono` with tabular figures. Message text is capped at
  92ch and uses `text-wrap: pretty`.
- **Grain.** `body::after` is an inline feTurbulence SVG at 5% so big flat
  panels stop banding. It is a `data:` URI, which the CSP's `img-src` allows;
  `test:prod` proves no violation.
- **Fonts: tried, not shipped.** IBM Plex, Figtree and Geist were bundled
  (self-hosted via @fontsource, nothing fetched) and photographed side by
  side. Wes could not tell them from the system font, so the packages came
  back out. Do not reopen this without a reason he can see.
- Rejected on purpose, per the research: magnetic buttons, tilt, shimmer
  headings, confetti.

## Done on 2026-09-18, later still: the sidebar can be rearranged

Server settings → **Layout**. One list in the order the sidebar draws it, a
handle on every category and channel, drag or arrow keys — the role list's
pattern, because two ways of reordering things in one app is one too many.
Moving a channel past a heading moves it into that category, and the note says
what that means: the category's permissions come with it.

`PUT /api/servers/:id/layout` takes the whole order and renumbers underneath
it, like the role reorder and for the same reason (one gesture, one request,
one audit entry). Two rules in it worth knowing: a channel the actor cannot see
is not theirs to arrange, keeps its place, and naming it is answered 404; and
any category change invalidates the permission cache, exactly as
`PATCH /api/channels/:id` does — the pure-reorder case rides the same blunt
refetch because it is rare and the refetch cannot be subtly wrong. Eight smoke
checks, including that a channel moved into a locked category through the
layout disappears for a member, and reappears when moved out.

## Found on 2026-09-18, later: voice presence went to everyone

Swept every broadcast for the shape of the two category leaks and found a third.
`voice_state_update` went to the whole server carrying the channel id, so a
member who could not see a private voice channel still learned it existed, who
was sitting in it, whether they were muted and whether their camera was on. The
traps list below already forbids this — a channel a member cannot view must
report "does not exist" everywhere, including the gateway — and it is call
metadata besides (GAMEPLAN 1b, finding 4).

Three places, and the third is the one that would have been missed: the live
event, the **ready frame on every connect**, and the **REST voice-states
endpoint**. All scoped now. The ready frame reuses the channel list it has
already filtered; the endpoint calls the same `visibleChannelIds` the detail
builder uses, so there is one definition rather than two that drift.

A departure is the subtle half: leaving says `channelId: null`, which names no
channel, so the scope has to come from the channel being *left*.
`clearVoiceStatesForUser` returns that now instead of discarding it. Five tests
over `announceVoiceState`, three confirmed to fail when the old broadcast is put
back.

This opened one gap and closed it: presence for a channel you have just been
given access to never arrives, because nobody moved. The client refetches voice
states on `permissions_stale` now, the way it already refetches the server.

The rest of the sweep found nothing. Roles, members and presence go to the whole
server by design and match what the ready frame already sends.

**Proven over the wire, not only in the hub harness.** The smoke test opens
real gateway sockets now (`Actor.socket()`), which is the one thing the REST
surface could not drive. Presence needs no media server, so this runs without
LiveKit: the owner joins a hidden voice channel with the camera on, and the
friend's socket hears nothing, the friend's fresh connect carries nothing, and
the voice-states endpoint returns nothing — then opening the channel makes the
person already in it appear, and a departure from a re-hidden channel reaches
the owner and not the friend. Eleven checks; two of them fail when the old
broadcast is put back. What is still untested is a **real call** on the real
box with three people, which was true before this and is M3's exit.

## Done on 2026-09-18: categories, and getting to the unread line

**The server told every member every category name.** Channels have always been
filtered by VIEW_CHANNEL, with a comment saying why — the name alone is
information — and categories sat one line above it unfiltered. A heading called
"staff-only" announced precisely what denying the channels beneath it was for.
They are filtered the same way now: you are told about a category when you can
see something in it, or when you may manage channels, because the empty one you
just made is yours to fill. `canSeeCategory` is the single rule, used by the
ready frame and by the three gateway events, so a category cannot arrive over
the socket that a reconnect would then take away. Deleting a category
invalidates permissions **before** announcing the orphaned channels, not after,
so those updates are addressed by who can see them now.

Verified against the running server, not by reading it: a member is told about a
category the moment a channel they can see lands in it, and stops being told the
moment it is locked, while the owner sees it throughout. Two smoke checks pin it.

**Categories were unreachable.** Full server API, no interface, and server
settings told you to "create one from the channel sidebar" — which the sidebar
could not do. Now the + is a menu, every heading carries a gear and a +, a
category has its own settings screen using the same overwrite editor one level
up, and a channel can be moved between categories from its own settings. An
empty category shows a line explaining why only managers can see it.

**The unread line was unreachable too.** It has been drawn since M5 and on any
channel with more than a screenful of backlog nobody had ever seen it: opening a
channel lands you at the newest message and leaves the line above the fold. A
bar at the top now says how many are new, jumps to the line, and offers Mark
read. It disappears once the line is on screen, watched with an
IntersectionObserver rather than measured on every scroll.

Two bugs found by looking at it. The line **never appeared for anyone who had
not read the channel before** — a read mark with no id, which is the normal
state of an unopened channel and the state of every seeded account, was read as
"nothing is new" while the badge beside it insisted the channel was unread. And
the bar said "jump to where you stopped" to people who had never started. The
rule now lives in `web/src/lib/unread-line.ts` as a pure function with eight
tests, for the same reason `soundFor` does: the badge and the line must never
disagree.

**The Embed links permission described link previews**, which this app
deliberately does not have. The row says so now instead.

**The seed has a real backlog in #session-planning**, because a feature nobody
can see in the seeded state is a feature nobody checks. `scripts/shot.mjs` takes
repeated `--click` and a `--hover`, because half these controls only exist under
the pointer and a screenshot that cannot show them cannot be used to check them.

## Done in the M5 session

**Reactions, mentions, replies and read marks.** Reactions are one row per
person per emoji per message, so a double click changes nothing the second
time, and every change answers with the message's whole set. Mentions are
resolved by the server when the message is written: an id that is not a member
is noise, nobody pings themselves, `@everyone` is a permission rather than a
string, and a ping only reaches someone who can already see the channel —
otherwise an unread badge would announce that a hidden channel exists and that
people in it are talking about you. **In an encrypted channel the server pings
nobody**, because it cannot read the body and will not guess. Editing
re-resolves who a message names but rings no bells.

Read marks live on the server, so they follow a person between devices, and
reading never goes backwards. Channels carry `last_message_id`, so painting a
whole sidebar costs no extra query.

**Links are only ever links.** Only http and https are turned into something
clickable; every other scheme comes out as flat text, which is the defence,
because `javascript:` and `data:` are how a body becomes code. A bare `www.`
gets https, never http. Every link opens with no referrer. **Nothing is fetched
to make a preview** — an unfurl puts a third party in the data path whichever
end does the asking (non-negotiable 1).

**The keyboard.** Ctrl+K goes to a channel by letters in order, searching only
what the client already holds, so no keystroke leaves the machine. Alt+arrows
walk channels and servers; stepping onto a voice channel selects it and never
joins it. Escape marks read, Up in an empty composer edits your last message,
Ctrl+Shift+K lists all of it. One rule underneath: a key pressed while someone
is typing belongs to what they are typing.

**Sounds.** Two sine tones for a mention, one quiet note for everything else,
made on the spot like the call chimes — no audio files. The decision of whether
to make a noise is a pure function with tests, because a client that pings on
everything gets muted and one that misses the message addressed to you is why
people go back. A burst is one sound, not one each. The tab title carries the
mention count.

**What is not done.** Wes has not used any of it. M5's finish line is his
verdict, not a passing test.

## Done in the voice session

Wes asked for everything that could be finished before he buys the droplet.
Two halves: get the deploy ready, and build voice against a local LiveKit.

**The production build had never started, and now it is rehearsed.** The first
attempt to run the bundle failed twice: the workspace package was left out of
it, and the migrations path only worked from source. Both fixed
(`server/build.mjs`, `findMigrations()`). `npm run test:prod` now does the whole
thing on every run: 13 checks, under the CSP we will ship, with the WebSocket
going through the proxy. Planting an inline script fails it.

**The client IP can no longer be forged.** `server/src/lib/client-ip.ts` reads
`X-Forwarded-For` from the right, skips loopback and non-addresses, and only
believes the header at all when the socket peer is local. Fastify's
`trustProxy` is off. Twelve tests, and `test:prod` checks that a forged header
does not dodge the rate limiter.

**bonesdeploy's source was read before any box exists** (v0.8.7, read-only
clone, never installed). What it found is in `docs/for-alex.md`, written for
Wes to send, with `docs/bonesdeploy-router.patch`. **The patch is untested.**
The short version: neither nginx layer passes WebSocket upgrades, the body cap
is 1 MB, the access log is on, the AppArmor profile would stop argon2 loading,
`init` overwrites our runtime files, and `server setup` reopens outbound
traffic. One thing we had wrong: the stock next and nuxt kits already use
`npm ci`; only the generic, sveltekit and vue kits use `npm install`.

**The deploy and box scripts are written. None has ever run on a box.**
`infra/custom/` is the bonesdeploy runtime, manifest, nginx template and
AppArmor profile. `infra/box/remote/` is the vault, the gated services, the
firewall, host hygiene, unlock and lock, and a LiveKit installer.
`scripts/box.sh` and `scripts/unlock.sh` run them from Wes's PC. The shell
scripts pass `bash -n` and that is the whole of what is known about them. The
runbook is `infra/box/README.md`. Treat every line as **unverified** until M0.

**The gateway relays voice keys without being able to read them.** It counts
epochs, sends `voice_membership` to the people in a channel on every join and
leave, and carries `voice_signal` envelopes between them. It refuses senders
who are not in the room, recipients who are not in the room, any epoch but the
current one, oversized envelopes and wrong shapes. Seventeen tests, and three
sabotages each fail them. One call per person: joining a channel on one server
leaves any call on another.

**A made-up device no longer slips past the pin.** Pins were per device, so a
relay inventing a fresh device id for someone already known got treated as
first contact. There is a `new-device` verdict now, and the call holds such a
device: no key is sent to it, its key is refused, it is left out of the
verification code, and a banner names the person and says what approving
means. Ten tests.

**The key provider would have thrown on the first frame.** LiveKit's worker
rejects raw AES-GCM keys; it wants HKDF or PBKDF2 material and derives the rest
itself. The import is HKDF now. Found by reading LiveKit's worker, confirmed by
the call test.

**The voice session, the call screen, and a test that holds a real call.**
`web/src/lib/voice-session.ts` and `web/src/components/VoicePanel.tsx`. The
panel says "encrypted" only when LiveKit reports E2EE on and every person shown
as secured is one whose key this device verified. Numbers that have not been
measured print a dash.

`npm run test:voice` passed all 19 checks on 2026-09-17 against the local
LiveKit: both sides secured, the same twenty-digit code on both, first contact
labelled as first contact, decoded audio energy climbing, measured stats in the
panel, a rotation when one leaves and rejoins, `known` the second time. The
sabotage is the one that matters: hand one side the wrong key and the packets
keep arriving while decoded energy stays at exactly zero. A third browser then
joins: all three hold one another's keys and agree on a new code, the newcomer
decodes both others, and when she leaves the two who stay rotate again.

**The bug that test found.** Its first run failed with one side secured and the
other stuck on "Securing..." for ever. Each handler awaits real cryptography
and nothing put them in order, so a wrapped key overtook the announcement sent
just before it, met a sender it had not admitted yet, and was thrown away. All
voice events now go through one in-order queue in `voice-session.ts`. No unit
test would have caught it; it needed two real browsers.

## Done in the security-review session

**The server-held voice key is gone, and what replaces it is built.** This was
finding 1 of the review and the only thing in it that was a real flaw rather
than a precaution. `generateChannelKey()` and the `voice_key` event are
deleted, with comments where they were saying why, because the next person to
need a voice key will look in exactly those two places.

`web/src/lib/voice-crypto.ts` is the replacement, about 450 lines of WebCrypto
and no new dependencies. Each device holds a non-extractable identity key, makes
a throwaway key per call and signs it, invents its own media key, and wraps a
copy of it for each other participant using a secret only those two devices can
compute. Every join and leave rotates. `docs/voice-e2ee.md` is the write-up the
GAMEPLAN promised.

**The malicious-server test exists, and it found a design bug.** Forty-nine web
tests, most of them a gateway free to tamper with anything passing through: it
substitutes call keys, substitutes identity keys, re-addresses a wrapped key to
a third person, replays one from an old epoch, relabels its epoch, flips a bit,
sends a second key for one sender, and forges an announcement. All refused.

The bug it found: each client was counting epochs on its own, so a device
joining a call in progress disagreed with the room and its keys never opened.
The epoch now comes from the gateway's membership event, clamped so it can only
go up. That hands the server the ordering, which it had anyway, and none of the
key material.

**Four defences verified by sabotage.** Removing the authenticated headers,
skipping signature checks, accepting any epoch, and letting a second key
overwrite the first. The first of those *passed* the suite on the first attempt
— the authenticated headers were covering a case nothing tested, because the
ECDH pairing and the HKDF info already catch every other tampering. The one
thing only they catch is a relay inventing a second device for somebody, so
there is a test for exactly that now.

**Photos no longer carry GPS.** Images are re-encoded through a canvas before
upload, which drops every metadata container at once. If an image cannot be
decoded the upload is refused rather than sending the original, which is the
rule the tests pin hardest. Proven in a real browser by `npm run test:exif`:
it builds a JPEG that really carries coordinates and searches the bytes that
come out, and it checks a 120x80 image comes back rotated to 80x120, which only
happens if the browser genuinely parsed the EXIF being removed.

![The EXIF check](shots/exif-check.png)

**A committed `.npmrc`, tested rather than assumed.** Install scripts off,
exact versions, and a seven-day hold on new releases. A clean `npm ci` installs
242 packages, everything builds, and all 239 production packages have verified
registry signatures. Worth knowing: `npm ci` ignores the hold because it
installs the lockfile verbatim, so the cooldown only bites when npm is choosing
versions — and it bit immediately, refusing a package published four days ago.

## Done before that

**The permission algebra has tests now.** Fifty of them over
`shared/src/permissions.ts`: the overwrite resolution order, the VIEW_CHANNEL
collapse, the mask wire format, and the rule that ADMINISTRATOR does not bypass
the hierarchy. Pure functions, so `npm test` runs in about a second and is
something you actually run before committing. `src/scripts/smoke.ts` still
covers the HTTP wiring against a live server; this covers the algebra under it.

**The tests were verified by sabotage, not by going green.** Five deliberate
breaks of the permission engine were each confirmed to fail the suite. One did
not: swapping allow and deny inside a level changed nothing any test could see.
That order is only observable when a single overwrite carries the same bit in
both masks, which `POST /api/channels/:id/permissions` already rejects as
`conflicting_overwrite` — so the invariant held, but the rule and the check
that protects it live in different files. Two tests pin it now.

**Category permissions, which was the hole.** A category is a permission layer,
not a heading in the sidebar. Its overwrites apply to every channel inside it,
underneath each channel's own:

    server roles  ->  category overwrites  ->  channel overwrites

Deny View channel for @everyone on a category and every channel beneath it
disappears, with nothing to configure per channel. Because the channel level
runs last, one channel can still allow itself back open, which is how a public
channel lives inside a private category.

**Not Discord's model.** Discord copies a category's overwrites into each
channel when you "sync" it. That is two sources of truth that drift the moment
somebody edits one channel, and a category screen that is then lying about half
the channels beneath it. Layering means dropping a channel into a locked
category locks it immediately and moving it out restores it, with nothing to
re-sync.

**Two cache holes this opened, and closed.** Moving a channel between
categories changes who can see it although none of its own overwrites changed,
and deleting a category removes a layer from every channel that was inside it.
Both now invalidate the permission cache. Neither was obvious; both were caught
by asking "what else does making categories matter change?" and then proving it
in the smoke test.

**The overwrite editor is shared, not duplicated.** Channels and categories run
the same algebra one level apart, so they use one component
(`web/src/components/settings/OverwritePane.tsx`). Copying 290 lines of
permission UI is exactly the drift the channel screen's own header warns about.

**Verified against the running server and the running browser**: the smoke test
went from 47 to 62 assertions, covering the category deny hiding a channel, the
channel allow overriding it, a second channel hidden by the same lock, moving a
channel out restoring it, a member without MANAGE_ROLES being refused, and
allow-and-deny-at-once being rejected. Then in the real client, clicking Deny on
View channel for the Text category wrote `deny: "1"` and `alex` immediately saw
only the voice channel — three text channels gone. Cleared afterwards; the local
database is back in seed state.

**One layout fix.** The category screen carries a third column, and the 900px
settings page left permission descriptions wrapping at 258px with 440px of the
window empty beside them. That section gets 1280px now.

## Done in the previous session

**Role reordering, which is the hierarchy editor.** Order is meaning in a role
list — the role at the top outranks everything beneath it — so dragging a row
is the edit, not a sort preference. Roles carry a grip; @everyone sits below a
divider because it is the floor and does not move.

**One request, not one per role.** A drag past four others changes five
positions. As five PATCHes that is five audit entries, five broadcasts and five
permission-cache invalidations for one gesture, with four intermediate
orderings on the wire that nobody asked for. `PATCH
/api/servers/:id/roles/order` takes the whole order, renumbers it in a
transaction, and emits one `roles_reorder` event carrying every role.

**The hierarchy rule here is stricter than it first looks.** Checking that each
role lands below the actor's own highest is not enough: it would still let them
shuffle the roles *above* them relative to each other, or push one of those
below their own. So every role at or above the actor's highest must arrive as
an unchanged prefix. The owner is exempt, as everywhere.

**Arrow keys work on the grip.** A hierarchy that can only be rearranged with a
mouse is a hierarchy some people cannot rearrange.

**Verified against the running server**, not by reading it: as owner, moving
the bottom role to the top renumbered all three and wrote a `role.reorder`
audit entry. As a moderator whose highest role is second from the top, a legal
swap below him returned 200, lifting a role over his own head returned 403
`You cannot move roles at or above your own highest role`, and a short list
returned 400 `incomplete_order`. In the client, an arrow-key move persisted to
the database, and holding the arrow key against the locked band did nothing at
all — no snap-back, no doomed request.

**One CSS bug found in the screenshot:** toggle rows were running their label
and description together as one line ("Show separately in the member
listHolders are grouped…"). The permission rows get two lines from
`.perm-text`; these carry their text in a bare span and needed it spelled out.

## Done two sessions ago


**The settings screen, which is what M2 was missing.** A full-screen overlay
rather than a dialog, because the role editor is two panes and the permission
lists are long.

- **Roles.** Create, rename, colour, hoist, mentionable, delete, and the full
  26-bit permission checklist with a sentence under every row explaining what
  the bit actually does. Assign and unassign the role from its Members tab.
- **Channel permissions.** Deny / inherit / allow per permission, per role or
  member, with the inherited outcome printed next to every neutral row so
  nobody has to hold the resolution order in their head.
- **Members**, with role toggles and kick and ban; **Invites**, with revoke;
  **Bans**, with lift; and the **audit log** rendered as sentences rather than
  a table of action strings and ids.

**Two rules made visible instead of hidden in an error.** A permission the
editor does not hold themselves is drawn disabled with the reason on hover,
and a role at or above their own highest is listed but locked. Both are
mirrors of `server/src/services/permissions.ts` — the server checks again on
every request, and if the two ever disagree the server wins.

**The inherited-permission hint is computed with `computeBasePermissions` from
the shared package**, the identical function the server runs, rather than a
second implementation written for the UI. Two implementations of a permission
algorithm drift, and the day they drift is the day this screen says a channel
is private when it is not.

**Verified by driving the real UI**, not by reading the code: clicked Deny on
one bit in `#general` and confirmed the server stored `deny: "64"`
(MENTION_EVERYONE) and wrote an audit entry; changed a role colour through the
save bar and confirmed it landed; signed in as `alex`, who has Manage messages
and Kick but not Manage roles, and confirmed the Roles, Bans and Audit log
sections and the channel gear are all absent for him.

**One CSS bug found and fixed:** `.field label` was styling nested toggle rows
as small uppercase captions, which turned a role name into a heading. It is
`.field > label` now.

## Profile picture, status line, pins: built 2026-09-21

The "quick four" minus stream quality, which was done earlier.

- `server/src/routes/profile.ts`: `PATCH /api/auth/profile` (displayName,
  statusText), `POST`/`DELETE /api/auth/avatar`, `GET /api/avatars/:userId/:id`
  (signed-in members only; not a public URL). New `avatars` table, `users.status_text`.
  Every change broadcasts a new `user_update` event to every server the person
  is in; the store rewrites members, message authors and the self user.
- The picture is scrubbed of location data and cropped square at 512px **in
  the browser** (`ProfileSettings.tsx`, reusing `scrub-image.ts`). The server
  stores what it is given, 2 MB cap, image types only.
- Status is one line, 80 chars, shown under the name in the member list and in
  the panel at the bottom (in place of "Online" when set). Empty = null.
- Pins: `messages.pinned_at`, `PUT`/`DELETE /api/messages/:id/pin` (Manage
  Messages), `GET /api/channels/:id/pins` (read history). 50 per channel. A
  pin button on the hover bar, a "pinned" tag on the row, a pin button in the
  channel header opening `PinnedMessages.tsx` (jump-to flashes the row).
- Migration `0007`: additive.
- Tests: smoke test has 10 new checks (93 total). No browser test for these;
  `docs/shots/profile.png` and `pins.png` were taken by a throwaway script.
  **Not yet tried by a person:** the actual picture upload from a file
  picker, and the "pinned" tag on grouped rows.
- Found on the way, not fixed: a zod `.parse` failure in any route is a 500
  ("Something went wrong"), because `app.setErrorHandler` does not know
  ZodError. `profile.ts` uses `safeParse` + `badRequest` instead. Worth a
  general fix: map ZodError to 400 in the handler.

## Desktop app updates itself: signed client updates, 2026-09-21

Wes asked whether every change needs a reinstall. It did. Now it does not.

- **Deploy with `bash scripts/release.sh`**, not `ship.sh` directly. It signs
  the client built from the current commit, commits the two signed files,
  pushes, deploys, and checks the box serves the version just signed. The tree
  must be clean first. `ship.sh` alone still updates the website, but installed
  apps would stay on the old client.
- An update is `web/public/desktop-update/client.bin` (every built client file,
  gzipped JSON, about 500 KB) and `client.json` (version, sha256, size, Ed25519
  signature over version + hash). Vite copies `public/` into the build, so the
  box serves them at `/desktop-update/` with no nginx change. The client the
  desktop app runs is the one built **on the PC**, not the one built on the box.
- **The signing key is `~/.scryproof/update-key.pem` on Wes's PC**, made the
  first time `npm run release:client` ran. Never printed, never committed,
  never on the box. The public half is `desktop/src/update-key.pub.pem`, baked
  into the installer. Restore the matching original private key if it is missing;
  keep the committed public key. If the original is irrecoverably lost, only Wes
  deliberately rotates it under an explicit recovery plan: every client must
  reinstall from a new installer. Wes saved a copy in Bitwarden as a secure note, 2026-09-21. Anyone
  who copies it can ship code to every installed app.
- The app (`desktop/src/main.js`, "updates"; `update-core.js` is the verifying
  part with no Electron in it): checks at start and every 10 minutes, verifies
  signature then hash, refuses anything not newer than what it runs (no
  replaying an old signed client), keeps the verified bundle in memory and
  serves from there, caches it in `userData/client-update/` and re-verifies it
  from scratch on every start. The page gets a banner, "A newer Scryproof is
  ready. Reload now", or "Reload when your call is over" in voice. Left alone,
  the update is simply in use next launch.
- `npm run dist` in `desktop/` signs a client too and writes
  `desktop/src/client-version.json`, so a fresh installer knows how new its own
  client is. Release right after building an installer so the two match.
- A reinstall is now needed only when the shell changes (`desktop/src/*`,
  Electron version). Shell auto-update is not built; it needs a code-signing
  decision first (money, Wes's call).
- Tests: `desktop/test/update.test.mjs` (8: forged key, changed bytes, changed
  version, moved signature, nonsense, climbing paths, wrong key type) and the
  end of `npm run test:desktop`, where a fake update server tampers, forges,
  serves the real thing, then replays an old one.
- Cost: about 500 KB added to git per release. If that ever matters, move the
  two files to an scp step.

## DM stage 3, the recovery phrase: built 2026-09-21

Twelve words that are a device. `web/src/lib/dm-recovery.ts` has the long
explanation; the short one:

- The words (BIP39, 128 bits) are turned into two P-256 keys, the same way
  every time. The public halves are published as a device whose id starts
  `recovery-`. Messages get locked to it like any other device. Typing the
  words into a new device rebuilds the private halves there. **The server
  holds public keys and locked copies, which is all it holds for any device.
  No words, nothing derived from them, no wrapped private key.** Rule 8 holds
  without an argument about what "backed up" means.
- **Vouching.** A device row can carry `endorsedBy`: a signature by another of
  the same person's devices. `assessDevices` trusts an unfamiliar device if one
  it already trusts vouches for it, and follows chains. The laptop that makes
  the phrase vouches for it, the phrase vouches back, and the phrase vouches
  for any device its words are typed into. So a friend's app trusts your new
  laptop without an Accept prompt, and your devices trust each other. A key
  that *changed* is never rescued by vouching. The server checks endorsement
  signatures to keep junk out; it cannot make one.
- **History from before the phrase.** `dm_message_keys.wrapped_by`: a copy of a
  message key made later by one of the reader's own devices (`rewrapKey`),
  opened against that device's key, and only if that device is trusted.
  `POST /api/dms/:dmId/keys` takes them, only for the person asking. Making a
  phrase sweeps every conversation; after that `passOn` runs on every fetch, so
  gaps (a friend whose app had not yet seen the phrase) close by themselves.
- The device that makes the phrase keeps nothing of it. A device the words are
  typed into keeps the DM private key as a non-extractable handle in IndexedDB
  (`dm-recovery` store, DB version 3), never the words or the signing key.
- Making a new phrase deletes the old recovery device on the server. One per
  person. Recovery devices are exempt from the 20-device pruning.
- UI: bottom of the DM sidebar (make / enter / make a new one), and a banner
  over any conversation with locked messages. The words are shown once and
  three of them are asked back before anything is published.
- New dependencies, web only, pinned: `@noble/curves` 2.4.0 (WebCrypto cannot
  derive a P-256 key from a seed) and `@scure/bip39` 2.4.0 (the word list and
  checksum). Same author as the `@noble/hashes` otplib already pulls in,
  audited, no network calls (grepped), past the 7-day cooldown.
- Migration `0006`: three nullable columns. Additive.
- Tests: `web/src/tests/dm-recovery.test.ts` (14, including forged and moved
  endorsements) and step 11 of `npm run test:dm`, which makes a phrase, opens a
  fourth browser as "Wes's new laptop", checks the history is locked, types the
  words, checks everything opens, that Alex was never asked to accept
  anything, and that no two of the words ever appeared in a request.
  Shots: `docs/shots/recovery-phrase.png`, `recovery-restored.png`.
- Honest limits, not yet fixed: whoever reads the words reads the DMs. A
  retired phrase still opens copies made while it was current, for someone who
  also has the account. A hostile server could leave the recovery device out
  of the list it hands a friend, and their messages would then not be
  recoverable (denial, not disclosure; `passOn` repairs it next time a real
  device of yours opens them).

## Private channels, mutes, the build stamp, and cheaper agents: 2026-09-21, later

Built after the recovery phrase and released together.

- **Private switch.** "Private channel" checkbox in the new-channel dialog
  and on a channel's Overview tab, with a roles list and a people list. It
  writes plain overwrites (deny View channel to @everyone, allow it to the
  chosen) and touches only that one bit, so the Permissions tab shows exactly
  what it did. Whoever flips it is always let in. `Channel.private` is read
  from the overwrites, never stored on its own. Server: `services/privacy.ts`
  (pure `planPrivacy`/`readPrivacy` with 8 unit tests), `GET`/`PUT
  /api/channels/:id/privacy` (Manage Channels), `private` in the create body.
  Client: `settings/PrivacyPicker.tsx`. 11 smoke checks. A private channel
  shows a small dot before its name in the list.
- **Mute a server or a channel.** Right-click a server icon or a channel for
  Mute/Unmute. Muted means no sound and no pop-up from there, even for a
  mention; the unread mark and mention badge still show. The notification
  timeline still lists it. Muted things are listed at the bottom of the
  notification settings with an Unmute button. Stored in localStorage with
  the other notify prefs, per browser.
- **Bad input is a 400.** `ZodError` in `app.setErrorHandler` now answers
  `invalid_request` with a plain sentence instead of a 500.
- **Forgotten uploads are swept.** `services/upload-sweep.ts`: attachments
  never attached to a message, older than 24 hours, are deleted (object then
  row), a minute after start and hourly. DM files (`dmFiles`) have the same
  shape and are NOT swept yet.
- **Build stamp.** The foot of the user menu (bottom-left, click your name)
  says `build <commit>, <time>` and, in the desktop app, `app <shell version>`.
  Wes asked for it so what he sees can be compared with what shipped. The
  update banner is the accent colour now: the first one was a thin grey strip
  and he did not spot it.
- **Video quality** (Wes, 2026-09-21: "let people stream their vids/cams at
  high quality"). Screen share already went to native size at 60 fps. Added:
  a camera quality choice in voice settings (720p or 1080p, 30 or 60; default
  720p30; up to 5.3 Mbit/s), VP9 for all video with VP8 as the fallback
  (voice-check proves VP9 is on the wire through the encryption), and a
  readout on the focused video ("1920x1080, 60 fps, VP9") measured off the
  <video> element itself so what a viewer actually gets can be read, not
  guessed. Remember adaptiveStream: a small tile gets a small layer on
  purpose; the full picture arrives when it is focused or full screen. The
  box forwards each stream to every viewer, so a 12 Mbit/s share to five
  people is 60 Mbit/s out of the droplet; fine for a game night, worth
  watching on the bandwidth graph if it becomes nightly. Under your own
  focused camera there is a grey line from `cameraReport()`: what was asked
  for, what the camera is giving, the most it says it can do, and a note
  that slower-than-it-could-be usually means a dark room. Wes's camera gave
  1080p at 15 with 60 selected; that line is the answer to "is my camera
  shit or is the app capping it" (the app never caps; the camera does).
- **Updates never act on their own** (Wes, 2026-09-21: "I don't want to auto
  open/close anything on anyones setups"). A reload-when-idle was built and
  reverted the same hour. The rule: the app checks every 5 minutes (shell
  0.3.0; 10 before) and shows the bar; a browser tab does the same by fetching `/` every 10 minutes and
  comparing the `assets/index-*.js` name (`watchSite` in `web/src/lib/desktop.ts`);
  the reload is always the person's click. Left alone, the new client is
  simply there next launch or next page load.
- **Two layers, one rule for installers.** Everything in `web/` reaches every
  app through the bar with no installer. Everything in `desktop/` (shell,
  tray, the update checker and its 5-minute constant, any native hook) is
  baked into the `.exe` and does not update itself, so shell changes ship as
  one installer that Wes hands out, not several.
- **Global push-to-talk and the installer link** (2026-09-22, shell 0.2.0).
  `desktop/src/push-to-talk.js` watches one key system-wide through
  uiohook-napi 1.5.5, vetted by reading it: no network code, the shipped
  `.node` imports only kernel32/user32/advapi32, and the installed binary's
  hash matched the one read. It runs only while the page asks (voice channel,
  push mode), reports held/released for that one key and nothing else, and
  does not take the key from the game. Browser and older shells fall back to
  the window's own key events (`holdPushKey` in `web/src/lib/desktop.ts`).
  `npm run test:desktop` proves the hook starts inside real Electron.
  electron-builder has `npmRebuild: false`: the prebuilt N-API binary is the
  point, and there is no Visual Studio here. The installer is served at
  **https://scryproof.com/download/Scryproof-Setup.exe** by the app from
  `<DATA_DIR>/downloads/` on the vault (`server/src/routes/downloads.ts`,
  `scripts/publish-installer.sh`), because GitHub refuses files over 100 MB.
  Two traps met on the way: after an `infra/` change, `bonesdeploy site
  runtime --yes` renders the nginx file but does not restart
  `scryproof-nginx.service`, so `systemctl restart scryproof-nginx.service`
  on the box is needed too; and `release.sh` curls health the instant the
  service restarts and can see a 502 that clears in seconds. Not yet tried by
  a person: holding the key with a game in front. Mouse buttons as the
  push-to-talk key are not supported yet.
- **Start with Windows, and the 5-minute check** (2026-09-22, shell 0.3.0).
  A checkbox in the tray menu, "Start with Windows (in the tray)", off until
  the person ticks it. Ticking it writes one Run entry for that Windows
  account (`app.setLoginItemSettings`, HKCU, nothing machine-wide) with
  `--hidden`, so at sign-in the app loads the page (gateway connects,
  pop-ups arrive) but stays in the tray until clicked: nothing appears in
  anyone's face. Unticking removes the entry. The menu re-reads what
  Windows has after each click rather than trusting the click. A development
  run (electron.exe) has the item greyed out. Same installer carries the
  update check moved from 10 to 5 minutes. Not yet tried by a person: the
  toggle itself, and a sign-in with it on.
- **Second agent batch: search, custom emoji, spoilers, DM file sweep**
  (2026-09-22). Briefs in `docs/briefs/`, one agent each in a worktree, the
  main session reviewed, merged and resolved the conflicts (spoilers and
  emoji both changed `splitContent` and the message renderer; groups are now
  mention 1, emoji 2, spoiler 3). What landed:
  - Search: magnifier in the channel header or Ctrl+F, Enter to search,
    results replace the member list, click jumps to the message. Server
    route `GET /api/servers/:id/search` only queries channels the caller
    has VIEW_CHANNEL and READ_MESSAGE_HISTORY in (`services/search.ts`,
    test in `search.test.ts`). DMs are not searched: the server cannot read
    them. Known limit, shared with pins: a hit older than the loaded 50
    messages scrolls to nothing. Fix is "load messages around an id";
    do it once for both.
  - Custom emoji: server settings, Emoji pane (MANAGE_SERVER), PNG/GIF/WebP
    up to 256 KB, 50 per server, scrubbed in the browser like avatars.
    `:name:` draws inline, `:` plus two letters autocompletes in the
    composer, "This server" row in the reaction picker, reactions stored as
    `:name:`. Image route is member-only. Migration 0008 runs at boot.
    Quirk: `:30:` in "12:30:45" parses as an emoji part and draws back as
    text, harmless.
  - Spoilers: `||text||`, blacked out until clicked, plain inert text while
    hidden so a link inside cannot be clicked early; `[spoiler]` in reply
    and notice previews.
  - DM file sweep: unclaimed `dmFiles` go with the hourly attachment sweep.
  Not yet tried by a person: any of it in the real UI. Unit, smoke, DM and
  desktop checks pass; search and emoji routes were exercised by hand
  against the dev server.
- **Third agent batch: jump to any message, timeout, block, /roll**
  (2026-09-22, same evening). Briefs in `docs/briefs/`; merged one at a
  time. Two of the three migrations collided on number 0009, so the later
  ones were dropped and regenerated on the merged schema (0009 timeout,
  0010 roll's `messages.kind`, 0011 blocks); do the same next time rather
  than hand-editing the journal. What landed:
  - Jump: `GET .../messages?around=<id>` (25 either side); the store holds
    a "window" for that channel, pages down as well as up, drops gateway
    messages while windowed, and forgets the window when you leave the
    channel. Pins and search hits land however old. DMs still give up on
    an unloaded message.
  - Timeout: `MODERATE_MEMBERS` (bit 26), `members.timeoutUntil`,
    `PUT/DELETE .../members/:id/timeout`, `assertNotTimedOut` on send,
    edit, react and voice token. The member list row has a menu (the `⋯`
    on hover, or right-click): Message, Block/Unblock, and for moderators
    Time out (1 min to 1 week) / End timeout. Typing indicator and voice
    occupancy are not gated; a file can be uploaded but not posted.
  - Block: `blocks` table, `GET/PUT/DELETE /api/blocks`, list rides in the
    `ready` frame. Server drops pings and badges from a blocked author and
    refuses DM open/send both ways with different wording. Client collapses
    their messages ("Blocked message. Show."), filters their reactions,
    silences notices, swaps the DM composer for Unblock, and has a
    "Blocked people" dialog off the user menu. No gateway event: a second
    window learns on reconnect.
  - /roll: `shared/src/dice.ts` (NdS, modifiers, kh/kl, adv/dis, 100 dice,
    2 to 1000 sides), `crypto.randomInt` on the server, stored as
    `kind: 'roll'` with plain text `2d6+3 = 11  [4, 4] +3`; rolls cannot
    be edited. Drawn as expression, big total, small faces.
  Verified by hand against the dev server (a timed-out member gets the 403,
  a bad roll the 400, block round-trips). Not yet tried by a person in
  the UI.
- **How the work was split.** Three of these (Zod, sweep, mute) were built by
  cheaper agents in git worktrees from a written brief, each ran the unit
  tests and committed on its own branch; the main session reviewed and merged.
  Lesson: never `git add -A` while `.claude/worktrees/` exists (it is
  gitignored now). The briefs that worked said: read CLAUDE.md, one job,
  which files, which tests, do not push, report exact test output.

## Where to pick up (written 2026-09-21, later still, for a fresh context)

Everything above this line is live on scryproof.com and reaches the
installed desktop app by itself within five minutes (ten on shell 0.2.0;
accent-coloured banner, "Reload now").

Not yet tried by a person: the private switch in a real dialog, the
right-click mute menus, avatar upload from a real file picker, real pop-ups
on Windows, 1440p60 share, the camera report line, the browser update bar
appearing in a tab left open. The build stamp works (Wes read it).

The stamp shows the commit the client was built from, which is the one
*before* the "Signed desktop client N" commit release.sh makes.

Do next, in this order:

1. ~~Global push-to-talk~~ shipped in shell 0.2.0; ~~start with Windows and
   the 5-minute check~~ shipped in shell 0.3.0 (both above). The link always
   hands out the newest: https://scryproof.com/download/Scryproof-Setup.exe.
   ~~Search, custom emoji, spoilers, DM sweep~~ and ~~jump, timeout,
   block, /roll~~ merged and deployed 2026-09-22 (two agent batches,
   above). Wes has not clicked through any of them yet: that is the next
   thing to do with him, screenshots in hand.
2. **Electron fuses**, and a plan for updating the shell itself (needs a code
   signing decision, which costs money, so it is Wes's call).
3. **UI pass.** Wes asked for it 2026-09-22. Read `docs/visual-plan.md`
   (three directions, built and screenshotted, he picks) and the-wall.md
   first. His screenshots, if any, are in `Pictures\Screenshots`.
4. Next agent batch (write briefs in `docs/briefs/` first): bookmarks;
   polls; voice messages. Main session: voice changers (Wes, nice to
   have; a node in the `voice-audio.ts` graph before encryption), group
   DMs, safety number, soundboard, phone layout. R2 stays flagged.

Deploy with `bash scripts/release.sh` (clean tree required). Local loop:
`bash scripts/dev-restart.sh` then `npm run test:smoke` on the clean
database; then `npm run seed` and `test:dm` / `test:desktop`. The seed
refuses a database that already has accounts, and the smoke test needs one
with none, so the order is restart, smoke, restart, seed, the rest.

## Next, in order

Rewritten 2026-09-21, after the desktop shell. The droplet, domain and M0 are
done; the old list here was about getting onto the box.

1. ~~Notifications, with a timeline.~~ Built and live, and muting one server
   or channel followed on 2026-09-21. Original note: Desktop pop-ups for mentions and DMs
   ("who, not what" for DMs), plus Wes's idea: an inbox that lists what you
   got, when, and from which server and channel, so a busy day can be traced.
   Built once for browser and desktop app.
2. **Desktop basics:** tray icon, start with Windows, global push-to-talk.
3. **Stream quality picker.** The streamer picks resolution and frame rate. No
   cap from us (Wes, 2026-09-21); add one only if bandwidth becomes a problem.
4. ~~DM stage 3: recovery phrase.~~ Built 2026-09-21, see above.
5. ~~The quick four~~ Built 2026-09-21, see above.
6. **Private channels in one click.** Hidden text and voice channels already
   work through permission overwrites (deny View Channel to @everyone, allow a
   role), and the server enforces it. What is missing is the Discord-style
   "Private channel" switch when creating one, with a picker for who gets in.
   Wes asked for this 2026-09-21.
7. **UI pass** (waiting on Wes's screenshots; read the-wall.md first).
8. Electron fuses, and updating the shell itself (client updates are done, see above). Then search, custom
   emoji, soundboard, phone, group DMs, safety number.
9. **Trey's E2EE hardening, PR #1 (`review/crypto-red-tests`).** Reviewed
   2026-09-25: merged to main with the review fixes on top (Wes: "you fix and
   then we can push all at once"; commit efa1697, Trey's commits intact).
   Fixed: (a) this device is never taken from the server's list, and a
   listing under its id with another key is unreadable, so "made by me" no
   longer skips acceptance; (b) live plaintext, or plaintext after a sealed
   message, is forged in a channel seen encrypted; (c) a device that has let
   nobody else in waits (`KeyWait('nobody-else')`) instead of making a key
   only it can open. Attack tests for all three in
   `review-channel-keys.test.ts`, red on the PR as it was. Smaller ones fixed
   too: DM "written" date, replay comments, `isApiUrl` backslash (was real:
   Chromium reads `\` as `/` on `app:`), `*.pem eol=lf`, voice "Let in" no
   longer waits on IndexedDB (the DM approval in `dms.tsx` still does; harmless).
   Tests 252/353/48. Still open: Wes's call on approving in a call = every
   channel (lean: keep, say so on the button); build and test the 0.5.3
   installer ourselves before members get it; everyone updates the same night,
   because mixed versions show mismatched call codes. Tell Trey his PR went
   in with changes on top (Wes sends it).
10. **Mac and Linux desktop builds.** Wes, 2026-09-25: it should work on all
   three; members use Mac and Linux. Research and plan later, after PR #1
   lands. Known work: electron-builder targets (AppImage, dmg), the updater
   only knows the Windows installer, uiohook push-to-talk fails on Wayland and
   needs the Mac accessibility prompt, system-audio screen share on Mac is
   unknown, and Apple notarization costs a yearly developer fee (Wes's call).
   Linux first; Trey can test it.

**Later, and flagged: Cloudflare R2 for file storage** (suggested by Wes's
friend, 2026-09-21). As asked it breaks non-negotiable 1: channel attachments
are not end-to-end encrypted, so R2 would hold members' files readable by
Cloudflare. Ways it could be made to fit: only ever store bytes that were
locked in the browser first (DM files already are; channel files would need
the same treatment, which means per-channel keys, which is M7 territory), or
use it only for encrypted restic backups, which is already allowed. Disk is
not a problem yet: the volume is 10 GB and can be grown. Talk it through with
Wes before building anything.

## Decisions made this session

- **LiveKit's embedded TURN, not coturn.** Credentials are per session and
  issued by LiveKit, and it is one less daemon to gate behind the vault. Same
  ports. Recorded in GAMEPLAN as a deviation.
- **LiveKit's signalling goes through nginx at `/rtc`, same origin.** The CSP
  stays `connect-src 'self'` with no second hostname in it.
- **The box's media address is read off its own network card.** LiveKit's
  default is to ask a Google STUN server. That is a third party, and our
  outbound firewall would block it anyway.
- **A new device for a known person is held until a human approves it.** First
  contact is still trusted on first use; a second device is not.
- **Voice events are handled strictly one at a time.** Slower by nothing anyone
  can measure, and the alternative loses keys.
- **LiveKit 1.13.6, not the three-day-old 1.13.7.** The same seven-day hold we
  apply to npm. The Windows binary's SHA-256 was checked; the Linux one has not
  been, and the installer refuses to run until its hash is filled in.
- **Not the reel-rival box.** LUKS, reboots and an outbound deny cannot be
  rehearsed on a machine that is serving something else.

## Decisions made building voice encryption

- **Pairwise sender keys, not MLS.** At twenty-five people MLS's scaling buys
  nothing, and the browser options are an unaudited TypeScript library or a
  Rust build compiled to WebAssembly. This is 450 lines over WebCrypto with no
  new dependencies, which means it can be read end to end — its own kind of
  security, given that nobody has audited the composition.
- **The epoch comes from the gateway, not from each client.** A device joining
  a call in progress cannot know how many changes it missed. The server gets
  the ordering, which it had anyway; it gets no influence on the key, because
  the key is fresh on every rotation whatever number arrives and the epoch can
  only go up. Wrong numbers make the call fail closed.
- **Refusals are silent and return null.** A call is a place where a hostile
  relay sends whatever it likes. Each of those is an event to ignore, not an
  error that tears down the call.
- **A changed identity key is never written over the old one automatically.**
  Silently accepting a new key is exactly the move a server in the middle
  needs. It takes a person clicking through a warning that names them.
- **Firefox is refused from voice, not accommodated by turning E2EE off.**
  livekit/client-sdk-js#2103 is open with no fix. Non-negotiable 2 has no
  "temporarily".
- **An image that cannot be stripped is not uploaded.** Falling back to the
  original would defeat the entire point of stripping it.
- **`voice-crypto.ts` lives in the web workspace and imports nothing from
  `shared`.** Key handling the server cannot import is key handling the server
  cannot accidentally acquire.

## Decisions made building categories

- **A category is a layer, not a template.** Discord copies overwrites into
  each channel on sync; we resolve through the category every time. No second
  source of truth, nothing to re-sync, and moving a channel in or out is the
  whole operation.
- **The channel level runs last and wins.** Otherwise "one public channel in a
  private category" is inexpressible.
- **Tests are verified by breaking the thing they watch.** A suite that has
  never been seen to fail is a suite that proves nothing. Five sabotages, and
  the one that survived found a real gap.
- **`npm test` is the pure algebra only.** Anything needing a live server goes
  in the smoke script. A test you have to set up a server to run is a test that
  stops being run.

## Decisions made reordering roles

- **Reordering is one request for the whole order, not a position per role.**
  Partial orderings on the wire are states nobody asked for, and each one costs
  a permission-cache invalidation.
- **Positions are renumbered densely from the top on every reorder.** The
  column is not unique and never was; treating the submitted list as the truth
  and rewriting the numbers under it removes the collision question entirely.
- **Roles above the actor arrive as an unchanged prefix or the request is
  refused.** Per-role bounds checking would still permit rearranging the band
  above them.

## Decisions made building the settings screen

- **Neutral is a first-class state in channel overwrites.** A two-state
  control cannot express "this channel has no opinion, inherit the roles",
  which is not the same as denying. Every row is Deny / Inherit / Allow.
- **Roles above yours are shown, not hidden.** Knowing a role exists is not a
  leak, and a hierarchy list with silent gaps cannot be reasoned about. They
  carry a lock and cannot be opened.
- **Every permission row carries a sentence.** A screen where each row is a
  two-word label is how someone hands a friend Manage roles without
  understanding they have handed over the server.
- **The audit log is rendered in sentences.** `channel.permissions` next to a
  UUID is the same information and practically useless.

## Decisions carried from the previous session

- **No Docker.** His buddy's deploy tool, `bonesdeploy`
  (https://github.com/AlextheYounga/bonesdeploy), is Rust, uses systemd plus
  nginx, isolates each site with its own Linux user and AppArmor, and keeps
  secrets in a GPG-encrypted file. GAMEPLAN.md was rewritten to match on
  2026-09-16; section 2b is the deploy brief. Nginx replaces Caddy.
- **PGlite for local development.** There is no Docker on the Windows machine.
  PGlite is Postgres compiled to WebAssembly, so a clone runs with zero
  installs and production uses the same SQL and the same migrations.
- **Dropped `@fastify/static`** over a high-severity path traversal advisory.
  Nginx serves the built client. The production dependency tree audits clean.
- **LiveKit tokens minted by hand** with `node:crypto` rather than the server
  SDK. About thirty lines, and it keeps a large dependency out of the process
  holding our data.
- **UUIDv7 ids**, so ids sort chronologically and message pagination needs no
  extra index.

## Traps for the next session

- **Voice has only ever run on one PC.** Two browsers, one local LiveKit, no
  NAT, no TURN, no packet loss. RTT 1 ms proves nothing about Atlanta.
- **Headless Chrome plays audio out of the real speakers.** Any new browser
  test that joins a call needs `--mute-audio`.
- **A declined command may already be running.** Twice Wes declined
  `test:voice` and the process carried on in the background. After a decline,
  look for the process before saying it never ran.
- **Long Bash heredocs with apostrophes fail in this Git Bash.** Use the Write
  tool for files like that. `.gitattributes` pins LF for the box scripts
  because they are piped over SSH.
- **LiveKit identifies participants by the token's `identity`, which is the
  bare user id.** Two devices for one person collide there. A call is one
  device per person until that is solved, and the key agreement already carries
  device ids for when it is.
- **Do not add a "call history" table.** Voice presence is in memory and stays
  there. GAMEPLAN 1b, finding 4.
- **Voice presence is scoped to the channel, and a departure carries no channel
  id.** Anything new that announces a voice state must pass the channel it is
  *about* — the one joined, or the one just left — not the `channelId` on the
  wire, which is null on the way out. `hub.announceVoiceState` is the only way
  in; do not reach for `broadcastToServer`.
- **`npm audit signatures` fails with the cooldown on.** That is the cooldown
  working, not a broken lockfile. Run it as
  `npm audit signatures --min-release-age=0`.

- **Do not weaken the 404-not-403 rule.** A channel a member cannot view must
  report "does not exist" everywhere, including the gateway. Returning 403
  confirms the channel exists, which leaks its existence and its id.
- **Permission masks are bigint, and JSON cannot carry them.** They travel as
  decimal strings. `drizzle-kit` also cannot serialize a bigint column default,
  which is why defaults use ``sql`0` `` rather than `0n`.
- **Anything that changes which category a channel is in must invalidate the
  permission cache.** The category is a permission layer, so moving a channel
  or deleting a category changes who can see what although no overwrite was
  touched. Both call sites do it; a third one will be easy to forget.
- **`npm run test:smoke` needs an unseeded server.** It registers its own
  accounts and the sign-up rate limiter counts the seed's four against it.
  Restart, then smoke; seed only when you want the client populated.
- **`hub.invalidateServerPermissions` is deliberately blunt.** It drops the
  cache and tells clients to refetch rather than computing a delta. Computing
  deltas is where privilege bugs live. Leave it alone.
- **Never kill every node process on this machine.** Use
  `scripts/dev-restart.sh`, which stops only the process on the API port.
- **The seed refuses to run on a used instance.** That is correct, not a bug.
  Restart first.
- Windows has no Docker and no Postgres. Do not write instructions assuming
  either.

## Open questions for Wes

- Domain name for the instance.
- For Alex: answered by reading the source. It does not pass WebSocket
  upgrades, in either nginx layer. `docs/for-alex.md` is the note to send him;
  sending it is Wes's call.
- The droplet. Local work that does not need a box is close to used up.

## Visual pass, 2026-09-22 (written at the session limit; picks up at 4:10am ET or later)

Live on scryproof.com: the voice-join fix (client 1790047346369). A join
that fails before the server lists you now shows its reason and the
button reads "Joining…". Wes's test user on Firefox saw the E2EE refusal
text as a result (Downloads/image.png); shorten that text and put the
installer link under it (`web/src/lib/voice-key-provider.ts`), once the
stylesheet is quiet.

**Not deployed, on `main` locally (pushed):** direction B, the candle-lit
hall, is the visual base (Wes: "I like B the most right now. Not crazy
about that specific background image but it could always be saved as a
'theme' someone could choose."), plus C's composer label ("I do like the
function at the bottom of C where it kinda reminds you what channel you
are chatting in"). Three directions were built blind of each other by
agents from `docs/briefs/visual.md`; branches `visual-a` (finished room +
four themes, Paper is the good one), `visual-c` (no rail, members drawer,
call strip) still exist for parts. Side-by-side: `docs/shots/visual-directions.png`.

**Wave two (`docs/briefs/visual-2.md`) is finished on `main` (commit
`6eac9ea`, 2026-09-22 morning), not deployed.** Four themes, chosen from
the user menu at the bottom of the sidebar (Themes): the hall (default,
direction B), the chamber (`scry`: a dark stone room lit from a basin of
water), the ridge (a campfire under a cold sky) and plain (the warm room
with no painting). The choice lives in this browser only, key
`scryproof.theme.v1`. Adding a theme is one file in `web/src/themes/`, an
`@import` at the top of `styles.css`, and an entry in `lib/themes.ts`;
`npm test` checks every theme sets every token the hall sets.

![The Themes dialog](shots/theme-picker.png)

![The chamber](shots/theme-scry.png)

![The ridge](shots/theme-ridge.png)

Each theme card in the dialog is painted by reading its own token block out
of the loaded stylesheets and setting them inline (`ThemePicker.tsx`), so
the card looks like the room before you click it. The screenshot script has
`--theme <id>`. Branches `visual-themes`, `visual-scry`, `visual-ridge` and
their worktrees can be deleted; `visual-a` (Paper theme) and `visual-c`
(no rail, members drawer, call strip) still hold parts worth lifting.

**Wes chose, 2026-09-22 morning, and it is live on scryproof.com
(client 1790082465860):** the chamber is the default, and there are no
gaps between the panels ("I like gaps none more"). He saw a 4px-seam
version and a flat version side by side and took flat: one surface,
hairlines where panels meet, no shadow, no rounded corners. `--gutter`
and `--radius-panel` stay tokens at zero. Of the paintings themselves:
"I'm not crazy about the actual background images but thats fine for
now". The generated SVG backdrops are a placeholder in his eyes; a better
painting is a later job, not a rebuild.

![The chamber, no gaps, as shipped](shots/app.png)

**Later the same morning, live (client 1790083800713): real paintings.**
Wes: "Can you just find some cool free images instead? Or log in to Gemini
and make some?" Three made through the `imagegen` skill (Gemini web, no
API, nothing in the data path; the JPGs are served from our box like any
other static file): the chamber (two variants, he picked B, a wizard's
room with a basin and a window), the hall (hearth and long tables), the
ridge (campfire under the milky way). Originals in `assets/gen/`, served
copies in `web/public/backdrops/`. The SVG generators are deleted. Panel
alpha on the three painted themes is 0.6 ("b open", chosen over 0.72 by
screenshot); at 0.82 the picture was a smudge and A and B were
indistinguishable in the app. Plain is unchanged.

![The chamber](shots/theme-scry.png)

![The hall](shots/theme-hall.png)

![The ridge](shots/theme-ridge.png)

**Firefox refusal, live (client 1790084289597):** two sentences and a
link to the installer under them (`voice-key-provider.ts` returns
`installer: true`, the snapshot carries it, `VoicePanel.tsx` draws the
link). Photographed from Chrome with the new `--user-agent` flag on
`shot.mjs`; channel buttons now carry their type as a class
(`button.channel.voice`) so the script can pick the voice channel.

![What Firefox is told](shots/voice-firefox.png)

**Notification volume, live (client 1790085165824):** Wes: "They are a
little quite right now." Notifications settings has a Volume row, 0 to
200%, in `notifyPrefs.volume`; both designed levels went up by half
(`notifySounds` in `notify.ts`). Not touched: the call join and leave
chimes in `voice-audio.ts`, which have no slider.

**Desktop pop-ups, as Wes asked how they work:** off by default; the
toggle in Notifications settings asks the browser for permission (must
come from a click). Browser: the site's permission plus Windows allowing
that browser to notify. Desktop app: `main.js` grants `notifications` to
our origin and sets the AppUserModelId, so the toggle just works, but no
person has yet seen a pop-up from the desktop app.

**The ridge is the default theme, live (client 1790096728918).** Wes,
mid-morning: "Make the ridge the default theme for people." `ridge.css`
matches bare `:root`, `scry.css` only its own attribute, THEMES leads
with the ridge. A saved choice in localStorage still wins.

**Formatting pass, live in the same client.** Wes: "Some of the text is
getting cut off. Some of the buttons aren't centered. I think in General
the text can be larger... more bold or more white on text so it's clearer
on background." His five screenshots showed the composer label clipping
"# ideas-suggestion", the server name ellipsized in the sidebar header,
and the hover tray's glyphs off centre. Shipped, all in `styles.css` and
the four theme files:

- Message text 16px in full `--text` (was 15px at 80% of it); author
  15px; timestamps 12.5px; "edited" 12px in muted. Body face 15px. Every
  readable size under 12px became 12px, 12.5 became 13, 13.5 became 14
  (glyph and avatar sizes left alone).
- Every theme's `--text`, `--text-muted`, `--text-dim`, `--text-faint`
  one step brighter. Not measured against the paintings; judged by eye
  on the four theme shots. If a theme's dim text still reads badly over
  its brightest patch, lift that theme's `--text-dim` alone.
- Composer label up to 32 characters before ellipsis; attach and send
  buttons 46px tall so they sit on the input's first line.
- Hover tray buttons 28px square, glyph on one line box (`line-height:
  1` on every `.icon-button`).
- Server name in `.sidebar-header-name` wraps to two lines, then clips;
  the three header buttons are 26px wide in `.sidebar-header-tools`.
- `.modal-body` has 16px under its last row.
- `.user-panel` wraps: identity first, the buttons in `.user-panel-tools`
  drop to a second row on the right when the five call buttons are up.

Before is in his screenshots (Pictures\Screenshots, 2026-09-22 11:33 to
11:35); after is every shot in `docs/shots/` retaken this morning:

![The ridge, default, after the pass](shots/app.png)

Wes has not yet looked at the live result.

**Next:** Wes's pick from the backlog, offered in this order: phone
layout, group DMs, Electron fuses, soundboard, safety number.

**From the friends' chat, 2026-09-22 (milky = Wes, lamp = a friend):**
1. Viewer chooses the video and screen quality they receive (LiveKit
   simulcast layer selection; receive side only, no effect on E2EE).
2. A green speaking ring on the name in the channel list and member
   list, not only in the voice view.
3. Camera and screen icons beside whoever is sharing.
4. "Google Drive for the exe": already covered by the one download link
   and the client self-update. Told Wes. The Electron shell itself still
   changes only by reinstalling from that link.

**Items 1 to 3 built and live the same afternoon, two clients.**

*Client 1790103773366, who is talking and who is sharing.* The speaking
ring reaches the channel list (`.voice-member.speaking`) and the member
list (`.member.speaking`); the member list marks who is in voice
(`.member.in-voice`, a sound glyph, tooltip names the channel); camera and
screen get drawn marks from `components/glyphs.tsx` in both lists. All
three read the call through `state/useVoice.ts`.

Found on the way: **the ring itself was broken.** LiveKit's
ActiveSpeakersChanged never fired in `test:voice`, so the voice tile
never ringed either. Cause not proven (the server has only packet
headers to go by with E2EE, and the fake microphone may sit under its
threshold). Fix that does not depend on it: `OutputMix` in
`voice-audio.ts` marks a person talking when a 20 ms slice of their
decrypted sound is over -45 dBFS, held 300 ms; `voice-session.ts` merges
that with whatever the server says. Screen-share sound never rings.

*Client 1790104273801, video you receive.* Voice settings, bottom:
"Video you receive", Sharp / Medium / Low (`receiveQuality` in
`voice-prefs.ts`). `capPicture()` in `voice-session.ts` calls LiveKit's
`setVideoQuality` on every incoming camera and screen, at subscribe and
whenever the pref changes; adaptive stream still fits the tile underneath
the cap. The connection panel shows "Video 1920x1080", the largest
picture arriving (`stats.receiving`).

The catch, and the trade made: **a screen share is now VP8 in two sizes,
not VP9 in one.** Chrome cannot encode a VP9 screen share with more than
one spatial layer (LiveKit forces L1T3), and LiveKit only takes VP9 as
rid-based simulcast on a server *newer* than 1.13.6, which is exactly
what the box and `.tools/livekit` run. So on VP9, Low had nothing smaller
to pick (the test proved it: 960 wide stayed 960). On VP8 with two
layers, Low takes 1920 to 960. Cameras stay VP9 SVC, whose spatial layers
the cap can pick. To get VP9 screen share back: upgrade LiveKit on the
box past 1.13.6 (`infra/box/remote/60-livekit-install.sh`, one version
string) and the local binary, then drop `videoCodec: 'vp8'` in
`setScreenShare`. Not urgent; nobody has said the share looks worse.

`test:voice` is 35 checks now (was 28 this morning): the ring and the
marks in both lists, the screen mark, Low shrinking the decoded width,
the panel naming the size, Sharp growing it back.

![Both lists during a call: in-voice marks, Alex ringed on the stage](shots/voice-lists.png)

**Wes has not yet seen either on the live site.** The plan he approved
had a third step: nothing, until he and lamp try a real call with a
share and one of them on Low.

**Evening: the picker fixed, and a theme that moves (client 1790105431614).**
Wes: every card's preview said "# the-hall" (now the theme's own name),
and the one-line moods are gone ("they don't need to read anything
really about the theme"). Then: "try something a little more fancy on a
new one. Maybe its like a video... fire flies / stars shining / embers /
maybe a river. Super subtle."

Not a video: a video file behind 60% panels would be megabytes for a
smudge, and it would cost battery on every laptop. Instead
`components/Ambient.tsx` owns the `.ambient` painting and a canvas over
it, and a theme asks for motion with `--ambient-motion` (every theme
declares it; the hall contract test enforces that). Words so far:
`embers` (sparks rising from `--glow-position` in `--glow-color`, dying
over 5 to 11 s) and `stars` (points in the top of the sky, each on its
own slow breath). Thirty frames a second, stops when the tab is hidden,
never starts under "reduce motion". The new theme `ember` ("The ridge,
alive") is the ridge's tokens plus `--ambient-motion: embers stars`.
The ridge stays the default and stays still.

Not built yet, and cheap if he wants them: `fireflies` (slow, greenish,
low in the trees), `smoke` (a soft column above the glow), `river`
(a shimmer band; needs a painting with water, none of the three have
one). A river would want the chamber's basin, not the ridge.

![The ridge, alive: embers over the fire, stars overhead](shots/theme-ember.png)

**House rule, live (client 1790105624485).** Wes: "auto-censor the words
bigballer, big baller, bigballa, bigballah. Or like replace it with 'I'm
an idiot'. It's an inside joke." `shared/src/house-rules.ts`, one regex
and the line to say; applied by the sender's client in `Composer.tsx`
(send), `MessageList.tsx` (edit), and `state/dms.tsx` (DM send and
edit), so it holds inside E2EE DMs and the server reads nothing. A
client older than this one would not apply it; they all update within
ten minutes. To add a rule, add a row to `HOUSE_RULES` and a line to
`web/src/tests/house-rules.test.ts`.

The seeded local database still has ~20 "new device" notices for wes from
headless shots; `shot.mjs` should reuse a device profile.

## Evening batch from lamp's notes, 2026-09-22 (client 1790108061747)

Lamp and Wes sent a second list. Built in this order, one commit each,
released together:

**Profile card.** "Make usernames / profile pictures clickable" and "do not
automatically open DMs... an overlay that allows you to choose message,
add friend, see profile" (lamp, with a Discord screenshot). Every name and
picture (member list, message authors, DM authors and header, voice rows
under a channel, your own picture bottom left) opens
`components/ProfileCard.tsx` beside the click: banner in their accent,
big picture with presence, name, `@handle`, nickname vs. display name,
status line, role chips, "In <channel>" with the sharing marks, "Here
since <month>", Message / Block (Edit profile on your own), and a line to
send a first message without leaving the card (`openWith` now answers
the dm id so the card can `send` to it). One provider in `App.tsx`; one
card at a time; placed by `lib/place.ts` (tested), a bottom sheet under
640px. There is no "add friend": DMs are open between people who share a
server, so there is nothing to add. The member row's right-click and the
"..." menu still hold time out and the rest.

![Alex's card from the member list](shots/profile-card.png)

**Picture viewer.** "Make images clickable so you can zoom in, copy,
save/download" (Wes). `components/Lightbox.tsx`: full screen, scroll to
zoom around the pointer (`lib/zoom.ts`, tested), drag, click to flip
between fitted and actual size, Copy (PNG to the clipboard, redrawn
through a canvas when the source is not PNG), Save (download under its
own name), Escape. Works the same on a DM picture, from the blob this
browser decrypted. `shot.mjs` gained `--eval "<js>"` and, in dev,
`window.__openPicture()` for the screenshot.

**Text styles.** "Very basic wysiwyg text markup options" (lamp).
`**bold**`, `*italic*`, `~~struck~~`, `` `code` `` are new part kinds in
`splitContent()` (`shared/src/validation.ts`), nested the same way as
spoilers, with the rule that italic must touch its text so `5 * 3 * 2`
is arithmetic. Still no markup parsing anywhere: parts become elements.
DMs now draw the same parts through the exported `Rich` in
`MessageList.tsx` (their own link-only pass is gone). Four buttons under
each composer (`components/MarkupTools.tsx`) and Ctrl+B / I / Shift+X / E
wrap the selection (`lib/markup.ts`, tested; applying twice takes the
mark off). Editing gives the markers back through `toDraft`.

![Styles drawn, and the buttons under the box](shots/markup.png)

**Phone drawers and install.** "Mobile friendly. PWA as the app. Can the
PWA have knowledge of when an update is available" (lamp). Under 640px
the servers and channels are a drawer from the left (the lines button in
every header, `components/DockButton.tsx`, asks the shell through the
`OPEN_DOCK` signal) and the members a drawer from the right (the member
count). Picking anything closes them. On a wide screen the `.dock`
wrappers are `display: contents`, so nothing there moved. Installable:
`web/public/manifest.json`, icons made from the desktop icon
(`web/public/icons`, PIL, one-off), and `web/public/sw.js`, a service
worker that caches nothing (the page is no-store and the app already
watches for a new build; a cache would fight both). "Install on this
device" appears in the menu behind your name only when the browser
offers it and never inside the desktop shell. Updates in the installed
app: the same `watchSite` check every ten minutes and the same
reload-when-you-choose banner, since it is the same page. **Untested on
a real phone**; the shots are a 390x844 headless window.

![Phone: the channel drawer](shots/phone-channels.png)

**Not built, written up instead:** group DMs and calls inside DMs, both
from lamp. `docs/briefs/group-dms.md` and `docs/briefs/dm-calls.md` say
what already fits and what assumes a pair or a server. Both are
main-session jobs (E2EE path, voice grants).

**Stars.** Wes: "for the alive theme, throw some stars shining in there
too." They were there and too faint. Brighter, 110 of them, and each one
flares for under a second every minute or two.

Tests: server 168, web 159. Nothing in this batch needed a migration.

**To-dos from Wes, 2026-09-22 evening (not started):**

- **Channel deletion.** Wes asked to "allow for channel deletion". It exists
  (channel gear, bottom of the settings, "Delete #name") but is gated on
  MANAGE_CHANNELS, and he hit this on lamp's server where he is not owner.
  Either he could not find it or he had no permission; ask which before
  changing anything. If it is discoverability, a Delete item in the
  channel's right-click menu next to the gear is the fix.
- **"Someone" for a member who was there.** FIXED in the night push, see
  the next section; the notes below are what was known before. Screenshots in
  `Pictures\Screenshots` at 16:13: Wes had just joined lamp's server
  ("Superest Secretest Seahorse"). The header said 2 members, the member
  list showed only milky, the voice row under #important said "Someone" and
  the typing line said "Someone is typing", while lamp's messages drew with
  his name and picture (message authors come with the message; the sidebar
  and typing line look people up in `state.members`). A minute later lamp
  appeared and the names filled in. So `state.members[serverId]` was
  missing the other member right after joining, and something later
  refreshed it. Suspects: `loadMembers` running before the join finished
  or against a stale list; the `member_join` fan-out not reaching a
  socket that subscribed to the server mid-session. Reproduce with
  `test:smoke`-style two-user join before guessing.

## The night push, 2026-09-22 (client 1790111550396)

Wes: "add like a thing somewhere that shows updates that have been pushed.
It doesn't notify them but they can see what has changed when they are
logged in. Also, I want you to make a theme for a user. I have two images
in my downloads for reference. Go nuts with the 'effects' / alive feel on
that one. Do those and whatever else you want to work on."

**What's new.** `web/src/changelog.ts` is the list, newest first, written
for a friend and not a developer (no file names, say what was wrong when
something is fixed). "What's new" in the menu under your name opens it
(`components/WhatsNew.tsx`, notes drawn through `Rich` so **bold** and
`code` work in them). A dot on your name and on the menu item means there
is an entry you have not read; opening the list clears it. Read state is
on this device (`lib/whats-new.ts`, tested), a first visit is not news,
nothing pops up and nothing makes a sound. **The release script now
refuses to ship when the top entry is not from today** (`SKIP_NOTES=1`
to override), so every release comes with a note or a deliberate
decision not to write one. `shot.mjs` takes `--store key=value`.

![The list, in the dusk](shots/whats-new.png)

**The dusk.** His two reference pictures were pink clouds under a teal
night sky with a crescent moon, and a pink dusk gradient under a starry
black. Two paintings through imagegen; `dusk-a` (clouds, moon, dark
bottom third) is the one; `dusk-b` came back with a paper border and is
kept in `assets/gen/` for the record. `web/src/themes/dusk.css`: indigo
surfaces, the clouds' pink as the accent, moonlight where the others
have gold, lavender dim text at 7.9:1. Effects, all in `Ambient.tsx`:
stars down to 60% of the window in warm white (`--star-color`,
`--star-depth`, new tokens the hall names and every theme sets), a
**shooting star** every twenty to fifty seconds, **haze** (five faint
patches of the glow colour drifting sideways, screened so they light the
clouds), and **glimmer** (twenty-two four-point sparkles in the accent,
a second or two each, mostly where the clouds are). Same rules as the
ridge: thirty frames a second, stops when the tab is hidden, never under
reduce motion. Whether it is too much is Wes's call; the knobs are the
constants at the top of `Ambient.tsx` and the word list in `dusk.css`.

![The dusk](shots/dusk.png)

**"Someone" after a join, fixed.** The cause was in the client, not the
gateway: `member_join` for a server whose roster this browser had not
loaded started the roster with only the joiner, and the loader in
`App.tsx` (`if (state.members[server.id]) return`) took that for a
complete list. So the person who just joined saw only themselves until
something else refreshed the roster. The reducer now ignores a join for
an unloaded roster; the roster is fetched whole when the server is
opened. No test: the reducer is not exported. Worth one if it ever
regresses.

**Not done:** channel deletion is unchanged (still gated on
MANAGE_CHANNELS, still the question of whether Wes lacked the permission
on lamp's server or could not find the button). Group DMs and DM calls
are still briefs.

Tests: server 168, web 161. No migration.

## Loaf and Forg, 2026-09-22 (client 1790113070879)

Wes: "This one is going to be extra wild. A theme called Loaf. Just have
100 versions of his face plastered everywhere in the background. Like a 5
year old would do. ... Then make another one called Forg. ... Frog vibe.
Go nuts with the 'Alive' effects too. And lets push it to a staging site
/ local host for me to view before pushing it live live."

**Staging first, then live.** The staging site was the Vite dev server on
this PC at `localhost:5173` against the local seed data (sign in as `wes`,
the seed passphrase in `shot.mjs`). He looked, said "Ship it", and it was
released. That is the order of operations for anything he wants to see
before his friends do: dev server, his look, `release.sh`.

**Loaf.** `scripts/loaf-collage.py` (PIL only) cuts twelve faces from
`Desktop\loaf` by hand-picked boxes, gives each a wobbly scissors edge
and a paper border, glues a hundred of them down at random sizes and
angles over dark paper with crayon scribbles, dims the lot, and writes
`web/public/backdrops/loaf.jpg` plus `loaf-faces.png`, a sprite sheet of
the twelve. **His pictures never left this PC**: no face detector, no
imagegen. The theme (`themes/loaf.css`) has panels at alpha 0.72, a step
more opaque than the painted themes, and asks for `faces glimmer`. The
`faces` word (Ambient.tsx) reads `--ambient-sprite`, a new token the hall
names and every theme sets (`none` elsewhere), and floats nine cutouts
around the room, spinning, bouncing off the edges. Told Wes the collage
is a public picture at a guessable path like every backdrop; he shipped.

![Loaf](shots/loaf.png)

**Forg.** One imagegen painting (`assets/gen/forg-a.jpg`, first try) of
a pond at dusk with a frog on a lily pad. `themes/forg.css`: dark water
surfaces, frog green accent, lily pink where gold is. Two more words in
Ambient: `fireflies` (26 wandering lights in the accent, each blinking on
its own period, kept to the lower three quarters) and `ripples` (a pair
of flattened rings every one to four seconds, low on the water). Plus
`haze` over the sunset and `stars` in the top 16%.

![Forg](shots/forg.png)

Eight themes now. The picker scrolls. Tests: web 161, server 168.

**To-do for the next round (Wes, 2026-09-22, closing out):** rename the
dusk theme to **"Ham"**. Done in the next section; the id stayed `dusk`.

## Commands and the characters, 2026-09-22 (live, client 1790117998502)

Wes: "I like the idea of commands. One that i think would be cool is to
use some of the characters from the meepo game. Maybe you can like do a
/Tang-jump and the characters jumps across the screen." Then: "or it can
kinda work like a soundboard where you open a panel and can click which
one you want to spawn." Plus lamp's list from the afternoon screenshots
(the `+` after reactions, emoji in the box with `:+1:`, styles when
editing) and the Ham rename.

**Characters.** All 27 from `CodeProjects/meepo-auto-battler` (his own
game). `scripts/meepo-sheets.py` (PIL) glues each one's five processed
jump frames into `web/public/meepo/<id>.png`, 640x128, transparent; 2.7 MB
in all, fetched only when one is drawn. `lib/commands.ts` is the list.
Rerun the script and paste its output there when a character is added
over there.

**How a jump travels.** `/tang-jump` is sent as its own text, a plain
message, kind `text`. The server does not know it is a command, there is
no migration, and it works inside an encrypted DM the same way. Every
client that sees the message *arrive* (`message_create` for the channel
being looked at; the DM store after decrypting, if that DM is open) asks
`lib/stage.ts` to play it, and `components/Stage.tsx` draws the character
hopping across a fixed layer over everything, five frames per hop on a
small arc, two or three seconds, then gone. The sender's own message
comes back through the gateway, so they see it too. In the history it is
a pill with the face, the name, and "again" (`PlayLine` in
`MessageList.tsx`, also used for DMs); clicking replays it locally. Under
"reduce motion" nothing runs and the pill is all there is.

**Two ways in.** Type `/` at the start of the box and the same list that
does `@names` and `:emoji:` shows the commands with faces
(`commandQueryAt`, `commandOffers`). Or the face button beside Send opens
`components/Spawner.tsx`, the board: every character, one click sends.
A click from the board leaves a half-typed draft and its files alone.
`/shrug`, `/tableflip`, `/unflip` are text commands, replaced in the box
before sending (`expandTextCommand`); `/roll` is unchanged (the server
rolls it).

![Tang, mid-room](shots/command-jump.png)

![The board](shots/command-board.png)

![The list](shots/command-list.png)

**Emoji by name.** `lib/emoji.ts`: a hand-picked table of a few hundred
names (`+1`, `fire`, `skull`, the table ones), expanded to the character
before sending, so the wire and the history hold the emoji itself. A
server's own `:name:` wins over the table and stays as the token. The
`:query` list now offers the server's first and then the built-in names,
with the emoji drawn in the row; `emojiQueryAt` allows `+` and `-` and one
character, for `:+1:`. The smiley beside Send opens the reaction picker
(now with a `place` prop) to put one in at the caret. Same in DMs.

**The + after reactions.** Shows on hover after the last reaction (or
while its picker is open), opens the same picker hanging left. lamp's
red-circle screenshot, exactly.

**Styles while editing.** The edit box takes Ctrl+B and friends and has
the four buttons under it, with "Enter to save, Escape to leave it".

**Ham.** `themes.ts` display name only; the id `dusk` stays so nobody's
choice resets. Said so in the changelog.

**Not done:** DMs have the two buttons and the expansions but not the
`/` list under the box (the DM composer has no offers list at all;
adding one is a copy of the channel one). Only the jump sheet is used:
attack, hurt, death and idle exist for every character and are one more
sheet each if he wants `/tang-attack`. No sound with a jump.

**Looked at and released.** He saw it on `localhost:5173` with the seed
passphrase in `shot.mjs`. He said staging first, then live; not released
until he says so. Tests: web 169, server 168. No migration.

**Still open from earlier today:** channel deletion (ask whether he
lacked the permission on lamp's server or could not find the button).

## Commands in DMs, Delete on the right-click, 2026-09-22 (live with the big one)

Wes, after the release: "I don't think it works on dms. I hit / but it
doesn't even show options. Check on than then see what else you want to
work on." Right: the DM composer had the two buttons and the expansions
but no list. Now it has the same `/` and `:` list as a channel, keyboard
and mouse, minus `/roll` (rolled by the server, which cannot read a DM).
`docs/shots/command-dm.png`. Tests 169.

Then, the thing I picked: **Delete channel in the channel's right-click
menu**, two steps, red, only with Manage channels (the server refuses
either way). `docs/shots/channel-menu-delete.png`. If Wes still cannot
see it on lamp's server, he has no Manage channels there and lamp has
to give it; that is the other half of the open question above.

Changelog entry `2026-09-22-dm-commands`. Not released: he has not seen it.

Wes: "Hold off on deploy. We can do a big one next. What else can we
build? Come up with a plan and we can give to sonnet or opus to build."
The plan is the third batch in `docs/briefs/README.md`: five Sonnet
briefs (invite link, polls, events, bookmarks, voice messages) and three
Opus briefs (soundboard, voice changers, initiative tracker), each a
file beside it. The DM commands and the Delete item ship with that
batch.

## The big one, 2026-09-22 night (live 2026-09-23 00:44 ET, client 1790124190233)

Wes: "Wanna fan out and tackle those?" Eight agents, eight worktrees,
all eight merged the same night. Sonnet built the invite link, polls
and bookmarks; Opus built events, voice messages, the soundboard, the
voice changers and the initiative tracker. Migrations 0012 to 0016
(events, bookmarks, polls, trackers, sounds), renumbered on merge by
deleting the branch's migration and running `db:generate` on top of
main, which is the clean way to do it. Tests: server 206, web 207;
`test:voice` all 35 with both voice branches in. Shots: `poll.png`,
`events.png`, `saved.png`, `invite-link.png`, `initiative.png`,
`voice-changer.png`, `sounds-pane.png`. Changelog `2026-09-22-big-one`.

![Polls](shots/poll.png)
![Initiative](shots/initiative.png)

**Things the agents decided that Wes should know:**
- Polls: votes fan out as `poll_update` with only the tally; your own
  picks come back in your own HTTP answer. The brief said to broadcast
  the message, which would have leaked picks. The agent caught it.
- Events: Manage events is a new permission bit (27), not on @everyone,
  so only owner and admins can plan until a role gets it. One-line
  change if the group should all plan. Reminders go from a once-a-minute
  interval in the one server process.
- Soundboard: the LiveKit grant now allows an `unknown` source track
  for anyone with SPEAK (the second audio track). Sounds use MANAGE_SERVER
  like emoji. A server mute blocks the soundboard client-side.
- Voice changers: uses LiveKit's track processor, not a hand-rolled
  swap; the meter shows the raw voice, "Hear it" plays the changed one.
  Robot at 40 Hz ring mod is a guess until someone listens.
- Voice messages: the server's inline type list lacks `audio/webm`, so
  the player fetches bytes itself. Releasing while the browser is still
  asking about the microphone sends nothing.
- Initiative: players cannot remove themselves or press Next on their
  own turn; only the starter or Manage messages. Encrypted channels
  refuse a tracker (the list is plain text on the server).

**Not tried by a person:** any of it. Voice messages, the soundboard in
a real call, and what the voice changers sound like most of all.

**Deployed** with `bash scripts/release.sh` after Wes: "Yea ship it".
The box applied migrations 0012 to 0016 on restart (17 rows in
`drizzle.__drizzle_migrations`; `poll_votes`, `events`, `event_rsvps`,
`bookmarks`, `sounds`, `trackers` all present), health came back, the
worklet is served at `/worklets/pitch-shift.js`.

**The jump fix, shipped in the same release (`1c1dfb0`).** Wes: "only
like the first time someone does one of the jump animations shows to
other people." Not the spam. `Stage.tsx` only played a spawn message
that landed in `selectedChannelId`, and joining voice selects the voice
channel, so after his friends joined the call every jump in #general
went to their history with no animation. The box journal showed both
users taking voice tokens right at the time of the test. Now a spawn
plays for everyone looking at the same server, whatever channel or
voice room is in front; a jump that lands while the window is hidden
waits (three at most, thirty seconds at most) and plays on return; and
`HEARTBEAT_TIMEOUT_MS` went 60s to 100s, because a hidden tab's timers
are throttled to once a minute and the sweep was cutting those sockets.
Could not reproduce headless any other way (dev and production bundle,
two users, spaced and overlapping). `vite preview` on 4173 now proxies
`/api` and `/gateway` so the production bundle can be tested locally;
`shot.mjs` takes `WEB_URL=http://localhost:4173`.

## Session A: backups and password reset, 2026-09-23 night

**Backups: live on the box, no deploy needed.** `infra/box/README.md`
"Backups" has the whole story and the restore steps for a fresh box. Nightly
at 08:00 UTC the box writes `/mnt/vault/backups/scryproof-<time>.tar.gpg`
(database as SQL plus uploads), encrypted to a key made on the PC by
`scripts/backup-key.sh`. Private half at `~/.scryproof-backup/` on Wes's PC
only. First backup, 34.8 MB, pulled with `scripts/backup-pull.sh` and
checked with `node scripts/backup-check.mjs`: 32 tables, 17 migrations, 254
messages, 238 DMs, 23 stored files, none missing, `RESTORE OK`.

Done 2026-09-23: Wes put `~/.scryproof-backup/backup-private-key.asc` in
his password manager (without it, the box's copies are unreadable if the
PC dies). Keep the file on the PC too; restores use it. Pulling is by hand for now; a Windows scheduled task for
`backup-pull.sh` is a change to his PC, so ask first. Destination decided
as the PC (free, his); object storage stays possible later with the same
encrypted files.

**Password reset: committed `fc25098`, not deployed.** From the PC, after
the person asked in person or on a call:

    bash scripts/box.sh reset-password <username>              (add --clear-2fa if the phone is gone too)

Prints a temporary password like `k7mp-2qxv-9hrt`, signs them out
everywhere, sets `users.must_change_password` (migration 0017). Until they
pick a new one the server answers only `me`, `password`, `logout` and
`context` (hook in `app.ts`), and the gateway refuses the socket; the
client shows `NewPasswordScreen`. DMs untouched. Logged, without the
password, to `/mnt/vault/logs/password-resets.log`. The box command
refuses to run until a build with `server/dist/reset-password.js` is
deployed. Test: `server/src/tests/password-reset.test.ts`. Needs a
changelog line when it ships ("If you forget your password, ask Wes...").

## Batch four, 2026-09-22 late (live 2026-09-23 00:00 ET)

Seven briefs in `docs/briefs/` (`screen-share`, `speaking-ring`, `drafts`,
`desktop-menu`, `people`, `account`, `small-wants`), built by agents in
worktrees and merged into main. After merge: `npm test` 208 server + 237
web pass, typecheck clean, build clean, `npm run test:voice` 41 of 41
(including the new two-screens block), `npm run test:dm` all pass (on a
fresh seeded database; the check now opens the DM through the profile
card, which it had not since the card arrived), `npm run test:desktop` all
pass. Changelog entry `2026-09-22-fourth` written. Desktop shell bumped to
0.4.0.

**Two screens at once.** Works in Chrome (the voice check proves it). Live
logs from Wes and his brother's try (both in the desktop app, both "with
sound"): zrhunter's share restarted four times in two minutes, then he
rejoined twice. Leading suspect, not proven: Electron's `loopback` sound is
the whole machine including the call, so two sharers feed each other.
Sound is now a choice, off by default; a share that stops says why; a
frozen screen says "No picture from X". Retest with sound off first; if a
share still dies, the new messages say which side. Still unanswered: what
each of them saw.

**The desktop shell changed** (right-click menu, the share menu's sound
checkbox, window zoom for the interface scale). The app updates only its
web client by itself, so these reach people only when they run the new
installer once. The interface scale shows a download link in an older
shell. Item 13 (the shell updating itself) would end this.

**Other notes from the agents.** Local names skip the DM device-warning
text on purpose (a pet name is the wrong thing to verify against). The
profile card bug was modals stopping `mousedown` on their content, fixed
by listening in the capture phase. The interface scale first set the root
font size, which moved almost nothing because the stylesheet is px; it is
now `webFrame.setZoomFactor` in the desktop app, and a Ctrl and + hint in
a browser. Account settings adds a `patchUser` action to the store
because the two-factor routes do not broadcast a user update.

**Jump "again" for everyone (added after the batch).** Wes: "i can see
when i click it, but others cant and vise verca". It was built that way:
the history line's "again" replayed only on the clicker's screen. Now it
asks the server (`POST /api/messages/:id/replay`, or
`/api/dms/:dmId/messages/:id/replay`), which stores nothing and sends
`spawn_replay` (with the jump's text) to everyone who can read the channel,
or `dm_spawn_replay` (the id only; the server cannot read a DM) to both
people. `Stage.tsx` plays `spawn_replay` exactly like an arriving jump; the
clicker's own copy comes back the same way, so it plays once. Needs Send
Messages, refuses anything that is not a jump, 10 per 30 s per person. If
the request fails it still plays locally. `server/src/tests/replay.test.ts`;
checked with two headless browsers both directions (the check script was a
one-off, not kept). DM path is typechecked, not browser-checked.

**To ship, when Wes says so:**

    bash scripts/release.sh                     (changelog must be dated today; re-date the entry if it is past midnight)
    cd desktop && npm run dist && cd ..
    bash scripts/publish-installer.sh

Then tell the group to download and run the installer once. Password
reset is live from then: `bash scripts/box.sh reset-password <username>`.

## Batch five, 2026-09-23 (live 00:55 ET)

Wes: "come up with the build plan... then ill have you fan out subagents".
Four agents in worktrees from new briefs (`shell-update.md`,
`emoji-search.md`) and the two DM briefs with a 2026-09-23 note each.
Merged in the main session. Tests: server 225, web 247, desktop 36, all
pass; `test:voice` 53/53 (DM call steps included), `test:dm` all pass
(three-person group included) on a freshly seeded database; `test:desktop`
passes. Shots: `docs/shots/emoji-search.png`, `docs/shots/group-dm.png`.

**The shell updates itself.** `npm run dist` also writes
`desktop/release/installer.json` (version, sha256, size, Ed25519 signature
with the client key but its own prefix `scryproof-installer`, so neither
signature passes as the other). `publish-installer.sh` sends both and
checks them; `/download/installer.json` serves it. The packaged app checks
at start and hourly, downloads to `userData/shell-update/`, verifies
(`desktop/src/installer-core.js`), offers "Restart to install" (or "when
your call is over"), then runs it `--updated /S --force-run` and quits.
**Every shell release must bump `desktop/package.json` version** or no app
offers it. The packaged app only ever talks to scryproof.com, so the full
cycle can only be tested after a deploy.

**Fuses** (read back from the built exe): RunAsNode, NODE_OPTIONS and
inspect flags off; cookie encryption, embedded ASAR integrity, only load
from ASAR on; file protocol extra privileges off. Cookie encryption keeps
old plaintext cookies readable (Chromium only decrypts rows that have an
encrypted value), so nobody is signed out; going *back* to 0.4.0 would
sign someone out once.

**Group DMs.** `dm_channels.kind` (`pair` | `group`) and `title`,
migration `0018_flimsy_wolverine.sql`. 3 to 10 people. Add, leave; last
one out deletes it. A newcomer reads from their join. Blocking inside a
group: the server drops the blocked person's key copy for the blocker, the
rest are unaffected. Group names are stored unencrypted (the picker says
so). **Open:** group messages are not signed by the sender's device, so a
member plus a hostile server could forge text under another member's name;
closing it means signing each message (format change, decide later).
Someone removed from a group is not yet pulled out of a running call.

**DM calls.** `POST /api/dms/:dmId/voice/token`, room `dm_<id>`, granted
on `dm_members`; voice state carries `dmId` and goes only to the DM's
members. One call at a time: starting a DM call leaves the channel.
Pair calls are refused across a block; group calls are not (main-session
call, same reasoning as group messages). Two merge bugs fixed here: the
store treated any voice state with no channel as leaving, so nobody saw a
DM call; and a CSS brace lost in the conflict blanked the dev page.

**Emoji search.** Searches `SHORTCODES` and the server's custom emoji.
The list is ~400 hand-picked names, not the full Unicode set; a full set
would need a generated data file (BUILD-ORDER 15b stays half-open).

**To ship, when Wes says so:**

    cd desktop && npm run dist && cd ..       (installer 0.5.0 + installer.json + a signed client)
    bash scripts/release.sh                    (migration 0018 runs on the box)
    bash scripts/publish-installer.sh

Then install 0.5.0 on Wes's PC (`/S`), check signed in and the fuses, and
prove the cycle: bump to 0.5.1, dist, publish, restart his app, watch the
banner and the silent upgrade. Then the group runs 0.5.0 once, for the
last time.

**Shipped 2026-09-23 00:50-00:58 ET** with Wes's go. 0.5.0 built, released
(client 1790138882935), published, installed on Wes's PC with `/S`; fuses
read back from the installed exe as listed. Then 0.5.1 (version bump
only, client 1790139149928) published; Wes's app, restarted, downloaded
and verified it by itself, showed the banner, and on his click upgraded
silently to 0.5.1. Migration 0018 ran on the box (`dm_channels.kind`,
`title` present). The group installs 0.5.1 from /download once; after
that, shell updates arrive by themselves.

**Small fix for the next shell release:** the installer that did the
upgrade stays in `userData/shell-update/` until the next launch, because
the tidy at start runs while the installer process still holds the file.
Run `tidyShellDir()` again a minute after start.

## Encrypted channels, stage 1, 2026-09-23 (built, not deployed)

Wes: "do what we should do" (next on BUILD-ORDER was Session D, M7). Design
first in `docs/channel-e2ee.md`; read it before touching any of this.

**The decision:** no MLS (GAMEPLAN M7 said look again; the look is in the
doc: 25 people, unaudited browser libraries, voice already said no). No new
dependency. One key per channel per epoch, made on a member's device with a
signed commitment, handed device to device with the DM keys, retired lazily
by the server when a holder should no longer read. Every message is signed
by the sender's device, which closes, for channels, the forgery gap group
DMs still have.

**Where it lives.** Crypto: `web/src/lib/channel-crypto.ts` (pure; 12 tests
in `web/src/tests/channel-crypto.test.ts` play a lying server; the signature
and commitment checks were each switched off once to prove the tests fail).
Working half: `web/src/lib/channel-keys.ts` (fetch, open, seal, hand out,
accept). Server: `server/src/routes/channel-keys.ts`,
`server/src/services/channel-keys.ts` (`freshEpoch` is the rotation), and
`checkSeal` in `routes/messages.ts`. Byte layouts both sides sign:
`shared/src/channel-e2ee.ts`. Migration `0019_awesome_the_captain.sql`
(`channel_epochs`, `channel_keys`, `messages.sender_device_id`,
`messages.signature`). The device keys moved from `state/dms.tsx` to
`lib/this-device.ts` so DMs and channels share one device.

**How it reaches the screen.** Gateway events now go through a queue in
`store.tsx` (`prepareEvent`): a sealed message is opened before the reducer,
the listeners or the notices see it, so the rest of the app sees an ordinary
message with text. History pages, pins and the saved list are opened the
same way. `Message.sealed` (client only) says ok / unverified / no-key /
forged / failed; `MessageList` draws each honestly. Notifications for a
sealed message say who, not what.

**Screens.** "End-to-end encrypted" tick in New channel (text only; cannot be
undone). An "Encrypted" button in the channel header opens the lock panel:
who holds the current key, any device waiting to be accepted, and what is
not encrypted. Files, voice messages, /roll, /poll, /init are refused in an
encrypted channel with a reason, and not offered. Shots:
`docs/shots/channel-encrypted.png`, `channel-lock-panel.png`,
`channel-locked-new-device.png`.

**Tests.** `npm test`: server 236 (11 new in `channel-keys.test.ts`), web
259 (12 new). `npm run test:channels` (new: three browsers plus a second
device for Alex) all pass; `npm run test:smoke` 104 pass; `npm run test:dm`
all pass (the device move touched it). Typecheck and build clean. Not run:
`test:voice` (needs local LiveKit; nothing in voice changed) and
`test:desktop` (nothing in `desktop/` changed).

**Also fixed on the way:** editing a message now updates the quote above
every reply to it, in every channel (it used to keep the old wording).
bytea columns were serialized with `row.x.toString('base64')`, which prints
"12,200,7" under PGlite; now `Buffer.from(...)`, as dms.ts already did.

**Friction to watch with real people.** A person's new device has to be
accepted, by anyone in the channel, before it gets the key; and that new
device will not *send* until it believes the device that made the current
key (its owner's old laptop, say). Both are one click in the lock panel and
both are the right call (a server that invents a device must get nothing),
but it is a click nobody has had to make in a channel before. A recovery
phrase typed on the new device skips both.

**Honest limits, in the doc:** no forward secrecy within an epoch (same as
DMs); the server can replay or reorder one of your own signed messages
within the same channel; reactions, reply pointers, mentions, authors and
times are visible to the server.

**To ship, when Wes says so:**

    bash scripts/release.sh          (changelog entry 2026-09-23-sealed is on top; migration 0019 runs on the box)

No installer: nothing in `desktop/` changed, and the app picks up the new
client by itself. After it is live, the M7 done-when: Wes makes an
encrypted channel and sends a line, and the main session runs a
`select content, ciphertext from messages` on the box over ssh (there is no
`box.sh` wrapper for psql yet) so he sees an empty content column and
gibberish. Screenshot it into this file.

**Next:** stage 2, files and voice messages locked in the browser
(`sealFile` in `dm-crypto.ts` is the pattern; the file key rides inside the
sealed body). Stage 3, turn encryption on for an existing channel.

## The push: encryption stages 2 and 3, and Wes's notes, 2026-09-23 (live 12:58 ET)

One batch on top of stage 1, shipped together. **Live 2026-09-23 12:58 ET**, client
1790180431870, all 22 migrations applied, shell 0.5.2 published
(installed apps offer it within the hour).

**Encrypted channels, stage 2: files and voice messages.** Locked in the
browser with a per-file key, the channel id bound into the lock
(`sealChannelFile` / `openChannelFile` in `channel-crypto.ts`). Uploaded as
`POST /attachments?sealed=1`: the server stores `sealed.bin`,
octet-stream, `attachments.sealed = true`. The real name, type, size and key
ride inside the signed, sealed message body (`files`); the client shows a
file only if its id is also among the message's sealed attachments.
`SealedFile.tsx` draws pictures, voice messages and download rows. The server
refuses a readable file in an encrypted channel and a locked one in a plain
channel. Migration 0020.

**Stage 3: switch on an existing channel.** Channel settings, "Turn on
encryption" then "Turn it on for good". One way, Manage channels, audited.
`channels.encryptedAt` (migration 0021); the timeline draws a line there.
Old messages stay readable; editing one seals it and the server clears the
readable copy.

**Group DMs: a member could post in another member's name.** Found while
listing what was left: in a group, every member holds the message key, so
one could re-lock someone else's key with new text. Each person's copy of
the key is now wrapped with the SHA-256 of the ciphertext in its label
(`scryproof/dm/wrap/v2`), so a copy only opens the message it was made for.
Old messages still open (v1); in a group they are tagged "sender not
proven". The attack test fails without the fix (checked by removing it).
**Leaving a group takes you out of its call**, so the key rotates away from
you; the test fails without that fix too.

**The house rule (bigballer), rewritten** (`shared/src/house-rules.ts`):
text is read the way a person reads it (NFKC, accents off, a look-alike
table for Cyrillic/Greek/leet, i and l merged, everything else dropped,
held keys collapsed), then matched. "a big ball of fire" is left alone;
links and mention tokens are skipped. Applied on the client before send and
on the server to channel text, display names, statuses, nicknames and voice
names, so an old client cannot slip past. Encrypted text is only caught on
the sender's device (the server cannot read it).

**Jump limit** says "That is a lot of jumping. Try again in Ns." on the
button, "again", and DM sends, instead of silence.

**From the agents (briefs in `docs/briefs/`), merged:**
- **Share picker** (`share-picker.md`), desktop 0.5.2: the shell sends
  screens and windows with thumbnails; `SharePicker.tsx` draws tabs, live
  previews every 2s, a sound switch. The shell only accepts an id it
  offered. Browser keeps Chrome's picker. Also: `tidyShellDir` runs again a
  minute after start.
- **Emoji browser** (`emoji-browser.md`): every emoji, Unicode data capped
  at Emoji 15.1 (1,898), categories, skin tones, search, recents.
  `scripts/emoji-data.mjs` regenerates `emoji-data.ts`.
- **Wes's notes** (`wes-notes.md`): opens at the bottom (`BottomPin`:
  late-loading pictures were pushing the view up), composer buttons
  centered, Lightbox (click does nothing, wheel zooms, double-click fits,
  backdrop closes), right-click volume menu in a voice channel
  (`VolumeMenu.tsx`).

**Choices the agents made that Wes may want to overrule:**
- Flags show as two letters on Windows (its emoji font has no flags).
  Fixing that means bundling a flag font.
- The right-click volume menu also appears outside a call (it sets the
  saved volume for next time).
- "Mute for me" is volume 0, not a separate switch.
- The share picker preselects the first screen.

![The emoji browser](shots/emoji-browser.png)

**Tests, 2026-09-23 afternoon:** `npm test` server 239, web 291. On a fresh
database: `test:smoke` 104 (it wants an *unseeded* database; seeded, it
fails at "owner can register"), `test:channels` all (new steps: a picture
and a file through a sealed channel, and switching a channel on),
`test:dm` all, `test:voice` 53 (needs `npm run dev:livekit`), `test:desktop`
38 + all. Typecheck and build clean. First runs of the browser checks after
a server restart can time out on a cold Vite compile; the rerun passes.
**Not tried by a person yet:** the share picker in the real app, the emoji
browser, the volume menu, the lightbox.

**To ship, when Wes says so:**

    cd desktop && npm run dist && cd ..       (shell 0.5.2 + installer.json + a signed client)
    bash scripts/release.sh                    (migrations 0019, 0020, 0021 run on the box)
    bash scripts/publish-installer.sh

Nobody runs an installer: 0.5.1 updates itself to 0.5.2. Then the M7
done-when: Wes makes an encrypted channel, sends a line and a picture, and
the main session runs `select content, ciphertext from messages` and a look
at the attachment on the box, so he sees nothing readable. Screenshot it
here.

**How the release went: the box ran out of memory.** The first
`release.sh` failed in the web build with "Failed to query unit state:
Connection timed out": the box has 1 GB and no swap, the app, Postgres and
LiveKit use about half, and the build peaks around 650-730 MB (measured on
the PC, including the minifier). The kernel killed nothing; it thrashed, and
the live site did not answer for a few minutes until the build gave up.
The build of the version that was live needs the same (660-680 MB): we were
already at the edge, not pushed over by this batch. A heap cap
(`NODE_OPTIONS=--max-old-space-size=320` in `02_build.sh`, kept) was not
enough; the second try froze the site again for about 4 minutes. **Fix: a
1 GB swap file on the vault** (`infra/box/remote/80-swap.sh`,
`vm.swappiness=10`). On the vault so paged-out memory is encrypted at rest
(finding 3); `scryproof-unlock` turns it on after mounting, `scryproof-lock`
turns it off before unmounting. The third deploy used 137 MB of it and the
site answered throughout except the usual restart blip. If a build ever
fails this way again, check `swapon --show` first: after a reboot the swap
comes back only with the unlock.

**Next:** the M7 proof. Wes makes an encrypted channel (or switches one on),
sends a line and a picture, then over ssh: `select content, ciphertext from
messages order by created_at desc limit 3` and the attachment row, shown to
him. Screenshot into this section.

## Review of the push, 2026-09-23 afternoon (live 13:26 ET, client 1790184320279)

Two reviewers went over the batch after it shipped. Real findings, all
fixed and deployed with Wes's go ("ok finish up")
(no shell change, no installer):

- **House rule, live bug:** `<bigballer>`, `<:bigballer:1>` and `<@bigballer>`
  passed untouched (the exemption skipped anything in angle brackets; only
  `<@uuid>` mention tokens and links are exempt now). Worse, "a big balance
  sheet", "the big ballet", "big ballroom", "Big Bailey", "a big bale of hay"
  were mangled, and since the server rewrites channel text before storing
  it, permanently. Now a real letter carrying the word on means it is a
  longer word, not the joke; "baller!" and "baller1" still count. Tests
  added for all of these. Known remaining dodge: "big ball er" (the
  ball-of-fire exemption). Anything already mangled in the database stays
  mangled; nothing was, as of 17:03 ET (checked the newest messages).
- Composer: a slowmode wait said "That is a lot of jumping" when the board
  was clicked, and a jump wait said "Slowmode" in the box. `cooldownFor`
  tells them apart.
- Editing an old message in a channel just switched to encryption failed
  silently (editor closed, nothing changed). It now stays open and says why.
- The "encryption turned on" line was drawn above the first *loaded*
  message even when the switch was further up; drawn only between two
  messages we hold now.
- "sender not proven" was shown on your own old group messages. Read the
  signed-in id through a ref: putting `selfId` in `toView`'s deps remade it
  at sign-in and the conversation never finished opening (test:dm caught it).
- Volume menu: Escape did nothing once the slider had focus.
- Picture viewer on a phone had no way to zoom at all after the click was
  removed: a tap now zooms in around the finger, a tap when zoomed fits.
- Attachment refusal wording for a stale client: "This channel is encrypted
  now. Reload the app to send files here."

Not fixed, for Wes to decide or for later:
- Flags category shows letter pairs on Windows (no flag glyphs in Segoe UI
  Emoji). Options: drop country flags on Windows, or bundle a flag font.
- Millisecond race: a plain message posted in the same instant the switch
  is turned on could land after `encryptedAt`. Close it with a re-check in
  the message insert.
- Emoji grid: ~1,900 tab stops, no arrow keys; Escape from the skin-tone
  popover closes the whole picker; share picker focuses the sound switch
  first. Low.
- The lock panel does not say the server sees that a file was sent and its
  size (it does). One clause.
- `desktop/test/share-menu.test.mjs` is not run by the root `npm test`.

Checks after the fixes: `npm test` 239 + 292; `test:channels` 53 pass;
`test:dm` all pass; typecheck and build clean. `test:smoke`, `test:voice`
not rerun (nothing they cover changed).

## Calls like Discord, 2026-09-23 evening (live 15:11 ET, client 1790190599411)

Wes's screenshots and notes after the push went live: "call in dm ui is
kinda bad. Make it look like discord", no new servers for anyone else,
guest access on the nice-to-have list, no profile pictures in calls,
messages stopping halfway across, several streams at once, stream quality
from inside the call, and "a flash or something if someone is calling you,
a small popup... a soft call sound".

- **The call** (`VoicePanel.tsx`, `VoiceStage`): one grid of 16:9 tiles
  for screens and people, sized from the room with a ResizeObserver
  (`tileWidth`, side by side preferred when it costs under a fifth).
  Screens first with a LIVE badge; people show their profile picture
  (`usePeople`) or initials on their accent; name pill with a mute or
  deafen mark; green ring when speaking. Click a picture to make it big,
  others go to a strip; the grid button puts everyone back. A second
  screen appearing while one is big goes back to the grid so both play.
  Round buttons along the bottom: mute, deafen, camera, screen, quality,
  hang up (aria-labels keep the old button names, and `clickButton` in
  voice-check reads aria-labels). Right-click or click a person without
  a camera for the volume menu. The inline slider on tiles is gone.
- **Quality in the call** (`CallQuality.tsx`): share resolution and fps,
  and what you watch (Sharp/Medium/Low), with a link to the full
  settings. A change while sharing is applied live (`retuneShare` in
  `voice-session.ts`: applyConstraints on the capture, encodings scaled
  on the sender). Best effort; the next share uses the choice regardless.
- **Ringing** (`IncomingCall.tsx`): a DM call going from nobody to
  somebody while you are connected and not in it rings: a card bottom
  right with Answer and Ignore, a soft three-note ring every 2.6 s
  (`notify.ts` `ring`, scaled by the notification volume), the window
  title blinking, and a system notification if the window is not in front
  and permission was given. Stops on answer, ignore, the call ending, or
  after 45 s. Silent on Do not disturb. Nothing new goes to the server:
  it reads the voice states it already gets. No taskbar flash: the
  desktop shell has no hook for it and adding one is a new installer.
- **Servers**: only the owner of the first server on the box may make one
  (`canCreateServers` in `services/servers.ts`, enforced in the route,
  sent in `ready` so the + is hidden). On the box that is milky; Lamp's
  server from 2026-09-22 stays theirs. Test: `server-create.test.ts`.
- **Messages** use the full width (the 84ch cap is gone).
- **New channel dialog**: the encrypted tick box sat centred above its
  label (`.field input { width: 100% }`); fixed for both tick boxes, and
  labels in sentence case. The note no longer says files are off in
  encrypted channels.
- **Guest access** written up under "Nice to have" in `BUILD-ORDER.md`.

Found on the way, NOT fixed: when you open a new conversation, your own
other devices are not told until they reconnect (the server sends
`dm_create` to the other person only). Sending it to the opener too broke
`test:dm` (the conversation never opened; a race with `openWith`, not
chased). `voice-check` used to lean on this via a leftover conversation;
it now opens the DM from the profile card.

Checks: `npm test` 240 + 292; `test:voice` 56 pass (new: it rings for
alex, the ring stops once he joins, the quality menu opens);
`test:smoke` 104 pass; `test:channels` all pass; `test:dm` all pass;
typecheck and build clean.

![grid](shots/call-grid.png)
![two screens](shots/call-two-screens.png)
![quality](shots/call-quality.png)
![ringing](shots/call-ringing.png)
![dm call](shots/call-dm.png)

## Who messaged you: faces on the rail, counts in the member list (2026-09-23, not shipped)

![Faces under the DM button, counts beside names](shots/unread-dms.png)

Wes asked for Discord's version. Built:

- **Rail:** every unread conversation (newest first, five at most) shows as
  the person's picture under the @ button, with its message count. A group
  shows its initials in a square. Click opens the conversation.
- **Member list:** a count beside anyone whose pair DM with you is unread.
  Clicking the count opens the DM; the rest of the row still opens the card.
  Offline rows dim everything but the count.
- **The count** is new: `DmChannel.unreadCount`, counted by the server in
  `describeDms` (other people's messages after your read point; reactions,
  deleted messages and people you blocked in a group do not count). Counting
  rows reads no text, so non-negotiable 8 is untouched. The client adds one
  per incoming message and zeroes it on reading to the newest.
  Test: `group-dms.test.ts`, "counts what is waiting".
- Known gap: a message deleted while unread stays counted until the list is
  fetched again (next reload).
- In headless shots the count never clears, because reading needs a focused
  window. It clears in a real one.

- **Profile card types on open** (Wes, same evening): the "Message @name"
  box takes focus when the card opens, so typing starts a DM without a click.
  Only with a mouse (`pointer: fine`); on a phone it would throw up the
  keyboard. Shot typed into it without clicking and the text landed.

Changelog entry is in. Waiting on Wes to say ship.

## Outbound firewall log read, and messages that expire (2026-09-23 late, expiry not shipped)

**Item 18, the firewall log (read only, nothing changed on the box).** Two
and a half days of kernel log (boot 2026-09-21 18:16 UTC to 2026-09-24 02:24):
122 outbound packets blocked. **None was the box starting a connection**: not
one SYN. Every one is the tail of a connection somebody else opened to us
(source port 22, 80, 443 or 5349, flags ACK/FIN/PSH, i.e. late replies after
the connection state was dropped, mostly to ssh and https scanners), plus
IPv6 multicast (MLD) at boot. Nothing listening makes outbound TCP right now;
the only UDP sockets are LiveKit and the DNS resolver.

The catch, stated plainly: outbound 80 and 443 are allowed to anywhere (apt,
certbot, the Node/npm installs need them). So this log proves nothing phones
home over *other* ports, and says nothing about HTTPS. OS timers that use
443: apt, certbot, fwupd-refresh, update-notifier-download. `motd-news` is
already off (`ENABLED=0`); podman has no containers. To close it: add
`ufw allow log out 443/tcp` (logs each new outbound connection) for a day,
then match every destination to apt, Let's Encrypt or fwupd. That changes
the box, so it waits for Wes. BUILD-ORDER 18b.

**Item 20, per-channel message expiry.**

![Messages last, in channel settings](shots/expiry-settings.png)
![The notice under the box](shots/expiry-composer.png)

- `channels.expire_after_seconds` (migration 0022), 0 = forever. Choices are
  `MESSAGE_EXPIRY_CHOICES` in shared: forever, 1, 7, 30, 90 days. The PATCH
  route refuses anything else; the change is audited.
- `services/message-expiry.ts` runs every 10 minutes: deletes the row
  outright (no tombstone), the attachment bytes first, then the row;
  reactions, bookmarks and poll votes go by cascade. Pinned messages expire
  too. Works the same on encrypted channels (it deletes ciphertext). If the
  channel's newest message expires, `lastMessageId` goes to null so the
  channel cannot sit unread with nothing in it.
- Gateway `messages_expire` removes them from open screens, no "deleted" line.
- A reply to an expired message loses its quote line and reads as a normal
  message.
- Settings warn in orange when a save will delete what is already older, and
  say backups keep them up to a month (box keeps 7 nightlies, PC keeps 30).
- Test: `message-expiry.test.ts` (3). `npm test` 244 + 292 pass, typecheck
  clean.
- Not done: DMs. They are E2EE and the item was per channel; a "disappearing
  DMs" switch would be its own piece (the server can delete sealed rows the
  same way, but both people's devices must agree).

Waiting on Wes to say ship, with the DM faces and the card from earlier.

## Hearth plays into Scryproof (2026-09-24, built in the Hearth repo, nothing shipped here)

Hearth (Wes's DM console, `../Hearth`) can now join a Scryproof voice channel
as an ordinary encrypted member and play the master mix. No server change.
The design and the audit against the non-negotiables are in
`Hearth/SCRYPROOF-BRIDGE.md`; the summary and the to-do list are in
`docs/BUILD-ORDER.md`, "Hearth on Scryproof".

What matters on this side:

- `web/src/lib/voice-crypto.ts` and `voice-key-provider.ts` are copied
  byte-for-byte into Hearth. Hearth's smoke suite fails when they drift, so a
  change here means copying again there.
- The gateway and `/api/auth/login` already accept a client with no Origin
  header and a cookie; that is how Hearth signs in. Nothing was loosened.
- Hearth joins with `selfDeaf: true` and `autoSubscribe: false`, so what the
  member list shows (deafened) is what is true (it cannot hear).

Proven with `node scripts/scryproof-bot-check.mjs` (Hearth), 16 of 16 against
local dev + local LiveKit, including the wrong-key sabotage from
`voice-check.mjs`.

![Hearth live in a Scryproof call](shots/hearth-bot-live.png)
![Hearth signed in, picking a channel](shots/hearth-bot-signed-in.png)


## The first install checks out, 2026-09-24 (finding 6 of the hostile-server review)

Signed updates keep the server out of the code members run *after* an install.
The install itself does not: the installer is served by the box
(`/download/Scryproof-Setup.exe`) and is not Windows code-signed, so a lying
server can hand a new member — or anyone reinstalling — a modified one. That
installer carries its own update key, so every later "signed" update would be
the attacker's too. One modified file at the start undoes all the signing after
it.

The cheap fix is a hash published where the box cannot reach it.
`scripts/publish-installer.sh` prints these at the end of a successful publish:

    Installer Scryproof-Setup-0.5.2.exe
      installer  SHA-256: <the installer's sha256>
      update key SHA-256: <the sha256 of desktop/src/update-key.pub.pem>

Paste both into the GitHub release notes, or into a message sent by hand. Not
just in a message that goes through the box, and not only in the release folder
on the PC: the box is what hands the installer out, so a value the box serves
proves nothing. Neither number is a secret — `update-key.pub.pem` is the public
half of the update key.

**Before running an installer**, check it against what Wes published, on
Windows:

    Get-ChildItem "$env:USERPROFILE\Downloads\Scryproof-Setup-*.exe" | Get-FileHash -Algorithm SHA256

That prints the hash of the file that is actually on disk. Compare it,
character for character, with the published one. A different hash means delete
it and do not run it. The update key's hash is for whoever builds releases
(Wes, Alex): it pins which public key the installers are built with, so a key
swapped in the repo shows up as a changed number. Members cannot easily read it
out of an installer; the installer's own hash is the check they can do, and it
covers the key inside.

Why not just code signing: Windows SmartScreen warns about an unsigned
installer already, and a certificate (OV or EV, money every year) would remove
that warning and let Windows itself reject a changed installer at the signature
check. That is Wes's call on cost. Comparing the hash costs nothing, and is the
part that has to happen first.

## The hostile-server fixes, 2026-09-24 (branch `review/crypto-red-tests`, not deployed)

`docs/reviews/2026-09-24-e2ee-hostile-review.md` found eight ways a server that
lies could read or fake encrypted things. This branch fixes all eight in the
code. Nothing is deployed: the box still runs `main`. Wes decides when this
ships.

**What members will notice**

- **Encrypted channels: "Let in".** A channel key now goes only to devices
  someone on the sending device has let in, not to every device the server
  lists. The lock panel (padlock at the top of the channel) shows who is
  waiting, each with a 20-digit safety number, and a **Let in** button. A new
  browser or phone waits until someone lets it in. Until then it sees
  "Locked." for new messages. People who used encrypted channels before the
  update keep the devices they had already seen: those carry over once, on
  first load. A device you let in counts in every channel, and accepting a
  device in a DM or approving one in a call counts too.
  ![The lock panel](shots/channel-lock-panel.png)
- **Compare numbers once.** Out loud, over something the server does not carry
  (in person, a phone call), read your number from the lock panel or a DM's
  "Check keys" button and check it against what the other person sees for your
  device. Matching numbers prove nobody is in the middle. This is the only
  check that catches a server that planted a device before this update, since
  such a device would have carried over.
- **A channel stays encrypted.** Once a device has seen a channel encrypted, a
  server claiming otherwise gets a note in the channel and is ignored.
  Unsealed messages dated after encryption started show as "Not shown:
  nothing here was sealed and signed by the person it names." The same check
  covers reply quotes, search results and saved messages. The device also
  refuses to go back to an older channel key.
- **DMs.** A message is sealed only for members of the conversation, and the
  conversation warns if the server lists a device for someone who is not in
  it. Reactions from devices this device does not trust are not counted. A
  message the server replays while the conversation is open is shown once. If
  the time a message was written differs from the time the server claims by
  more than five minutes, the message says when it was written.
- **Voice.** A server can no longer seat a fake copy of you in a call, and the
  verification code everyone compares is computed over your real key. Under
  the digits, the code box now names whose keys they cover ("Covers: you,
  Alex, Mara."), and says to check that list is who is really in the call.
- **Desktop app.** Server answers the app fetches for itself can no longer run
  script or steer the app window. This needs a new signed desktop build.

**What Wes needs to do**

1. Review, then merge and deploy when ready. The web client changes ship with
   an ordinary web deploy. Nothing on the server changed.
2. Build and sign a new desktop release for the Electron fixes, then publish
   the installer hash off the box (see the section above).
3. Decide on Windows code signing (a yearly certificate). This is optional,
   and the hash check is free.
4. Tell members about "Let in" and comparing numbers before the update lands,
   so a locked message from a new phone isn't a surprise.

**What this does not fix**

- **Removing someone.** When the server reports a removal, the next message
  moves to a new key the removed person does not get. A server that hides the
  removal can keep them on the list. Stopping that needs a membership list
  signed by the people in it (MLS, milestone 7). The lock panel says this.
- **Memory is per browser.** A new browser, or one whose site data was
  cleared, starts with no memory of which channels were encrypted or which
  devices were let in. If the browser's storage cannot be read at all, the
  device cannot use its own keys either, so encrypted channels and DMs are
  locked on it. Plain channels still work, and it refuses plaintext only in
  channels it has seen encrypted since the page loaded.
- **DMs still trust on first sight.** A person's first device is believed
  when first seen, as before, and only a safety-number comparison proves it.
  A server can still withhold or reorder DMs.
- **Who is in a call.** The server decides who is listed in a call. It can
  add a participant nobody has met before, with a key of its own, and that
  participant gets the call's key like anyone else. Everyone's verification
  digits still match, because everyone's list includes it. It shows by name in
  the code box's "Covers:" line, which is read from the call's own key list
  rather than the server's picture of the room, so a hidden listener is named
  there too. The defense is people reading that line. Signed membership would
  fix this along with removals.
- **Plaintext from before encryption was turned on** is shown as the server
  stored it, and is only as trustworthy as the server: it could have written
  or backdated any of it. A server can also make encryption look like it
  started earlier than it did, which hides real old messages behind "not
  shown". It cannot make encryption look like it started later.

**Verification.** Root gate: server 252/252, web 344/344 (including every red
test from the review), typecheck and build clean. Desktop: 44/45; the
push-to-talk test needs `uiohook-napi`, which is missing on the dev machine and
was failing before these changes. Browser checks on fresh databases: channels
56/56, DMs 94/94, voice 57/57. The channel check now has members let each other
in, which is the new behavior; the voice check reads the code box's "Covers:"
line. Every new test was watched failing with its fix removed. The Electron
changes are covered by unit tests but were not run inside Electron. The voice
"approve" path, and the store's wait for the channel memory before judging the
first messages after sign-in, have no automated check.

## Ship review, 2026-09-25 (feature branch only; not deployed)

Reviewed `review/crypto-red-tests` against `upstream/main` at `2cf3edf`,
including the original hostile-server findings. The feature branch is ready
for Wes's review. Main and the live site were not changed.

For the maintainer's Claude agent: read
[`reviews/2026-09-25-maintainer-agent-handoff.md`](reviews/2026-09-25-maintainer-agent-handoff.md)
for the complete finding map, rationale, residual limits and review targets.

The final review found and fixed these gaps:

- Forged channel messages could still display images or recordings, and a
  server could append an unsigned attachment to a valid signed message.
  Forged rows now expose no files; sealed rows retain only encrypted file IDs
  named by the authenticated body, including when reopening cached messages.
- Channel-memory writes could fail silently. Encrypted sends now wait for
  transaction commit and stop on failure; retries persist even the same epoch.
  A failure while merely observing a channel shows a warning to keep the
  window open and repair storage before reloading. An observation that was
  never saved cannot protect a later session.
- Accepting a device in a DM or call left active channels using stale
  acceptance results. Local acceptance now refreshes those results and
  reopens messages marked unverified.
- Accepted channel holders had no visible safety numbers. Every holder's
  device now has its ID and number, including devices carried over from the
  old pin store. The number cache binds both the person and fingerprint.
- The DM key panel omitted your own additional devices and could show a stale
  list. It now includes those devices and refreshes the list on opening.
- The desktop shell version is **0.5.3**, with matching lockfile metadata, so
  a newly built signed installer can update existing 0.5.2 installations.

![Channel holders and their safety numbers](shots/channel-lock-panel.png)

Verification on Node 26.10.0, npm 11.19.1, Chromium 153.0.8010.52 and Electron
44.4.3 on Linux:

| Check | Result |
| --- | --- |
| Root unit suites | Server 252/252; web 348/348 |
| Typecheck and production build | Pass; existing bundle-size warning remains |
| Desktop unit suite under Xvfb | 47/47 |
| Browser channel suite, fresh local database | 58/58 |
| Browser DM suite, fresh local database | 95/95 |
| Browser voice/video/screen-share suite | 57/57, including wrong-key controls |
| Real Electron smoke suite | Pass, including uploads, native PTT and signed updates |
| Hostile API response in real Electron | Headers enforced; API navigation refused; HTML script did not execute |
| Real IndexedDB commit failure | Aborting after put success rejects the write; retry commits |

The Electron smoke used an isolated copy and a throwaway signing key; Wes's
release key was neither needed nor changed. The attachment and persistence
regressions were observed failing before their fixes; disabling acceptance
refresh reproduced the stale verification status. The new DM browser check
caught the stale device-list bug before its fix. The first voice run was
invalidated by development reloads; the stable rerun passed all 57 checks.
The channel panel screenshot was inspected. The storage warning's state was
unit tested and reviewed; disk-full UI behavior was not injected in a browser.

For Wes: merge when ready, deploy the web client, then build and sign desktop
**0.5.3** and publish its installer hash off the box. There is no server change
or migration. The existing limits remain: trust on first use in DMs, membership
lists supplied by the server, and browser code supplied by the server. Windows
installer operation and production TURN were not tested in this review.

## "How Scryproof works" walkthrough: built 2026-09-25, not released

Wes, mid-release of 0.5.3: "Maybe we have like a 1 time 'How the app works'
tutorial at the beginning... in laymens terms... The importance of each
relative item." Eight cards, each pointing at the real part of the screen when
it is on screen (a lit hole in a dimmed page), otherwise centred: welcome,
servers, channels, in a call (the RTT/Jitter/Loss/TURN row and Verify),
what the server can't read (and what it can: who, when, reactions, channel
names), letting a device in, DMs and the recovery phrase, your corner (settings,
menu, the update bar). No sound; Skip, Escape, or Done, and it never comes back
by itself. "How Scryproof works" in the menu behind your name reopens it.

- Shows by itself once to everyone, members from before it shipped included
  (Wes chose this 2026-09-25: "Yea i'm cool with that"). Once per device and
  browser, keyed on `scryproof.walkthrough.v1`.
- Waits for any open dialog (an invite link's Join) to close before showing.
- Not built on `Modal`, so the check scripts' `.modal` selectors never hit it.
  `scripts/shot.mjs` marks it done unless `--walkthrough` is passed.
- Files: `web/src/lib/walkthrough.ts`, `web/src/components/Walkthrough.tsx`,
  `WalkthroughGate` in `App.tsx`, menu item in `UserPanel.tsx`, `main.tsx`,
  styles under `.walkthrough-*`. Test: `web/src/tests/walkthrough.test.ts`.
- Shots: `docs/shots/walkthrough-1.png`, `walkthrough-servers.png`,
  `walkthrough-letting-in.png`, `walkthrough-corner.png`, `walkthrough-phone.png`.
- To release: add a dated changelog entry, then `bash scripts/release.sh`.
  Web only; no desktop shell change.

## Soundboard clipper and per-sound volume: built 2026-09-25, not released

Wes: "Adding a sound should let you clip it so you can pick exactly what the
sound sounds like. And there should be a button to kinda preview the sound so
you can adjust the volume level before adding it. Basically they add the song
and it sets the default volume for that sound. Then others can turn down all
soundboard sounds if they want."

- **Picking a file** (the board's Add sound tile, or Server settings > Sounds)
  now takes any audio the browser plays, a whole song included (up to 50 MB and
  10 minutes; `SOURCE_BYTES`/`SOURCE_SECONDS` in `web/src/lib/sound-cut.ts`).
  The clipper (`web/src/components/SoundClipper.tsx`) shows the whole file as a
  strip and a close-up 30 seconds around the clip; drag either edge or the
  middle, click the strip to jump, arrow keys nudge (shift for a second at a
  time). Play/Stop plays exactly the chosen part with a moving line, at the
  volume on the slider (0 to 200%).
- **Only the clip is uploaded.** It is resampled to 48 kHz, faded 8 ms at each
  cut, encoded with WebCodecs `AudioEncoder` (Opus, 96 kb/s, about 180 KB for
  15 s) and wrapped in Ogg by `muxOggOpus` in `shared/src/ogg.ts`. A browser
  without `AudioEncoder` can still add a file that is already the whole clip
  (`uploadAsIs`), and is told to use the desktop app or Chrome otherwise.
- **The server now checks the length of Ogg uploads** by reading the last page's
  position (`oggSeconds` in `shared/src/ogg.ts`, checksums verified, one stream
  only, Opus or Vorbis), no decoding. Over 15 s is refused `sound_too_long`; an
  unreadable Ogg is refused `not_a_sound`. WebM and MP3 are still bounded by the
  1 MB cap only. The upload is read whole (at most 1 MB) before anything is stored.
- **Per-sound volume.** Migration **0023** adds `sounds.volume` (integer percent,
  default 100, so existing sounds are unchanged). Set by the uploader in the
  clipper; a manager can change it later with the slider beside each sound in
  Server settings > Sounds (`PATCH` takes `name` and/or `volume`, 0 to 200,
  `invalid_sound_volume` otherwise). The player applies it before the clip goes
  into the call (`playSound(url, volume)` in `voice-session.ts`), so everyone
  hears the same level; each listener's own Soundboard volume then scales it.
- Tests: `web/src/tests/sound-clip.test.ts` (selection rules, waveform peaks,
  Ogg written and read back, tampering refused), `server/src/tests/sounds.test.ts`
  (volume stored/defaulted/refused/changed, Ogg length refused, stored bytes
  unchanged). End to end in real Chrome: `node scripts/sound-clip-check.mjs`
  (cuts 12.5 s from a generated song, uploads at 140%, fetches it back
  byte-identical, decodes to 12.50 s, a 20 s cut is refused). It found a real
  bug on the way: Node's `Buffer.slice` is a view, so the checksum check zeroed
  the stored file's checksums. Fixed; the server test now compares stored bytes.
- `scripts/shot.mjs` takes `FAKE_MEDIA=1` for a fake microphone and autoplay, so
  a call (and the soundboard in it) can be photographed.
- Shots: `docs/shots/sound-clipper.png`, `sound-clipper-playing.png`,
  `sound-clipper-board.png` (in a call, playing), `sound-clipper-phone.png`.
- To release: needs a dated changelog entry; migration 0023 runs on deploy. Web
  and server only, no desktop shell change. Anyone on the old web client while
  others upgrade simply plays sounds at 100%.

## Strong noise suppression and the dropdown fix: LIVE 2026-09-25 21:14 ET (client 1790385137643)

Released at Wes's word ("deploy it") with `release.sh`, then
`bonesdeploy site runtime --yes`. **Trap:** runtime rewrote
`/srv/conf/scryproof/nginx.conf` but the per-site nginx
(`scryproof-nginx.service`, which has no reload action) kept serving the old
policy. It took `systemctl kill -s HUP --kill-whom=main scryproof-nginx` on
the box, a graceful reload. After any change to the policy, check the live
header: `curl -sI https://scryproof.com/ | grep -io "script-src[^;]*"`.
Proven live: the header carries 'wasm-unsafe-eval', and a headless Chrome on
scryproof.com loaded the model and got sound through it. Desktop app users
get Standard until shell 0.5.4 ships. The mute work below was stashed for
the release and put back uncommitted afterwards.

![Noise suppression in the voice settings](shots/noise-suppression.png)

**Why.** A friend's microphone ("seth mic goes nutty when he hits his mic")
made a metallic ring every time it was touched. Wes recorded it with OBS
(`Videos\2026-09-25 20-33-20.mkv`, 21 s). The spectrogram shows a thump and
then about two seconds of low tones (around 60 to 80 Hz and 233 Hz) beating
ten times a second. That is steady enough to sound metallic and sudden
enough that the browser's suppression, which only learns steady sounds,
never catches it. Likely a boom arm or stand ringing; that is inference.

**What.** Voice settings has Strong / Standard / Off under Noise
suppression, default Strong. Strong is RNNoise (`@sapphi-red/web-noise-suppressor`
0.4.0, MIT; 0.4.1 is newer than the npm install cooldown allows) running in
an AudioWorklet on the sender's device, before the voice changer and before
encryption. Its two files are served from our own server. Standard is the
browser's. The two are never both on. "Hear it" plays you back through the
same chain.
- `web/src/lib/noise-model.ts`: loads the model, loaded with `import()` only
  when Strong is chosen.
- `MicProcessor` (was `VoiceEffectProcessor`) in `voice-effects.ts`:
  microphone, then model, then changer. Changes are queued one at a time.
- The app's audio context now runs at 48 kHz, which the model needs.
- Models are pooled, not destroyed: the package's worklet listens for
  "destroy" on a port it never starts, so a destroyed one would keep running.

**The policy change.** WebAssembly needs `'wasm-unsafe-eval'` in
`script-src`. It allows compiling WebAssembly and nothing else; eval of
JavaScript stays blocked. Added to the nginx template (both places) and to
the desktop shell's policy. **Deploying this needs
`bonesdeploy site runtime --yes`** as well as the normal ship, or the site
keeps the old policy and everyone silently gets Standard. The desktop app
runs the client under the shell's own policy, so **Strong starts working in
the app only with shell 0.5.4**; until then it falls back to Standard and
the settings say so.

**Proven.** `npm run test:noise` (after a web build) runs the model in real
Chromium under the policy from the nginx template, and checks that under
the old policy it refuses to start. With clips from Wes's recording
(`node scripts/noise-check.mjs <dir of .f32 clips>`): the ring after the
knock drops about 50 dB from a quarter second in; speech changes by 0.3 dB;
the thump itself (the first quarter second) gets through. Synthetic white
noise is treated unevenly (1 to 20 dB between runs), so the no-clips mode
only checks that the model ran. `npm run test:voice`: 57/57 with Strong as
the default. Web tests pass.

**Dropdown fix.** "In call, gear, voice settings, open a dropdown, it kicks
you back to the top." `Modal` re-ran its focus-the-first-field effect
whenever `onClose` changed, and every caller passes a fresh arrow while the
call panel re-renders about once a second. Now it runs once. Proven in a
real call: a focused dropdown lost focus and scrolled from 1252 to 181
within 4 s on the old code, and kept both on the new.

**Not done / not proven.** Nobody has heard Strong on a real call yet. The
first quarter second of a knock still gets through; Discord's Krisp is
better at that. Also in the recording: from 7 s to 11.5 s someone's audio
is cut off hard at 1.6 kHz, which sounds muffled; Strong cut most of that
section too, which suggests it was mostly noise, the "sometimes static /
feedback" in the channel. Unconfirmed.

**Left alone.** Uncommitted mute work from an earlier session (mute and
deafen tones, "you're muted" note, `MuteStatus`, `mute-state.ts`,
`scripts/mute-check.mjs`, `docs/shots/muted-*.png`) is still in the working
tree, untouched and uncommitted. It includes a real fix: pressing
push-to-talk, or talking past the threshold, while muted switched the
microphone back on. Needs a review and Wes's word before it ships.

**From the group's ideas channel, 2026-09-25 (not built):** FullLoaf: "share
game when you share screen, or have the option to do either screen or
game", and "different sounds for joining, calling, dm, and text channel".

## DONE (live 2026-09-26, last section) 2026-09-25 night: the mic-knock blast (Wes: "its better, but def still happens... really research how we could solve this")

**Measured on Wes's recording** (`Videos\2026-09-25 20-33-20.mkv`; the working
copy is `full.wav` in the session scratchpad `rec\`; recut it with ffmpeg if
it's gone):
- Normal speech: 10 ms loudness median -33 dBFS, 90th percentile -22.
- Worst blast at 12.70 s: 10 ms loudness -6 dBFS, peak -0.6 dBFS. That is
  ~27 dB over normal talk. Energy: 19% at 60-100 Hz, 37% at 100-150 Hz,
  plus a broadband burst from 2 to 13 kHz lasting ~120 ms (a plosive pop or
  a rub?). A speech burst follows it.
- Knock thump at 18.66 s: **86% of its energy at 60-100 Hz, peaking at
  79 Hz.** Speech peaks at 140-180 Hz. A 100 Hz high-pass alone should take
  most of a pure knock.
- RNNoise (live now) removes the ring after ~250 ms but passes that first
  quarter second.

**Research (subagent, sources in the transcript):**
- No app publishes a fix for the leading edge. Krisp is documented as not
  handling "very loud or irregular" sounds.
- Chrome removed its own keyboard-click suppressor (M131) and every `goog*`
  constraint (Chrome 134).
- `autoGainControl: true` is AGC2. Its limiter only guards near 0 dBFS and
  has no look-ahead, so AGC can boost a hot mic's knock. Mumble's lesson:
  only let gain rise during speech.
- DynamicsCompressorNode is not a brick-wall limiter: 6 ms pre-delay and
  automatic makeup gain.
- DeepFilterNet3 has a web build (mezonai/mezon-noise-suppression), but it
  is ~24 MB, adds 40 ms, and loads from `blob:` URLs our CSP blocks. It is
  not proven better on thumps.
- Hardware: Windows Mic Boost to 0 dB, a shock mount, sleeve the arm springs.

**Plan being tested (ranked):**
1. Sender side, after RNNoise and before encryption: a 100 Hz high-pass
   plus our own look-ahead limiter ("loudness guard": learns the person's
   talking level, ceiling = level + N dB, 5 ms look-ahead, 120 ms release),
   possibly with a transient ducker.
2. The same guard on the listener side, per incoming voice, so an old
   client or a broken setup can't blast anyone.
3. Only if needed: DeepFilterNet3.

**State of the code (uncommitted, untested):**
`web/public/worklets/loudness-guard.js` is written. Its header claims a
twin `guardBlock` in `web/src/lib/loudness-guard.ts` that does NOT exist
yet: write it (the pattern is `voice-effects.ts` `shiftPitch`) or drop the
claim. The lab script is `lab\lab.mjs` in the session scratchpad: a copy of
`scripts/noise-check.mjs` with a chain-configurable runner (highpass,
rnnoise, compressor, guard). Copy it into `scripts/` to run; it needs
`web/dist` built and a `CANDIDATES` JSON env var. **The first lab run wrote
no output and printed nothing**; debug that first (probably the
`/worklets/` path or an exception swallowed by the `tail`).

**Next:** get the lab producing A-F wavs. Measure each event's peak and
10 ms loudness, and the speech median (it must not move more than ~1 dB).
Pick the chain, wire it into `MicProcessor`
(microphone, high-pass, model, guard, changer), and add the per-voice guard
on the receive mix in `voice-audio.ts`. Extend `test:noise`. Then show Wes
before and after wavs of the 12.70 s blast. Tell Seth about Mic Boost and
Automatic volume. Consider making AGC default off, or letting gain rise
only during speech.

**Update 2026-09-26 00:30 (mic knock):** the lab ran. The first run hung
because a 21 s result is too big for one CDP reply; the lab now stashes
the result on `window` and pulls it back in 500 kB slices. The guard's
tests are in (`web/src/tests/loudness-guard.test.ts`, loads the shipped
worklet in Node; the false `guardBlock` claim is gone). Measured on the
recording: the handling blast at 12.7 s goes from about 27 dB over his
talking to -20 dBFS (gentle, 14 dB headroom) or -24 (firm, 10 dB), with
speech moving +0.4 or -1.7 dB. A plain compressor lifted speech 10 dB and
the ring with it: dropped. The loud moments at 4.0 s and 5.7-5.9 s sit at
150-500 Hz, voice-shaped, so RNNoise passes them; handling or laughing
is unknown. Wes has `Videos\Scryproof mic test\` (original, live now,
gentle, firm) and was asked: gentle or firm, and what were 4 s and 6 s.
**Not wired into the app yet.**

## 2026-09-26: Loaf v2, the bottom bar, the soundboard up front

LIVE 2026-09-26 05:33 ET with the guard (last section). Wes: "for now lets go with 3 and go absolutly
nuts with the effects and alive feel ... make that Loafv2", then "improve
how the soundbaord works and is found. Make it as easy to find as discord",
and the bottom left "hard to see and aren't intuitive".

**Loaf v2** (commit ad29f97). Seven rounds of paintings for FullLoaf
(everything in `Downloads\Campfire theme options\`); he picked the party
at the fire, then Wes picked the lace-cut silhouettes. `imagegen` gained
`--image` (paste a picture into Gemini and ask for an edit), which is what
kept the background identical across the character passes. The effects
are one Ambient word, `camp` (`camp-scene.ts`), every point in the
painting's own pixels mapped through the cover arithmetic: stars only where
the painting is sky (read from the image), moon halo, shooting stars,
birds, two fog bands and low mist, smoke, fire flicker and sparks, the
wizard's crystal (motes, and a cast every 10-20 s), the warlock's violet
wisps, the druid's glow and falling leaves, the wolf's eye (blinks),
fireflies. `shot.mjs` gained `SETTLE_MS` and `BARE=1`.

![Loaf v2](shots/theme-loaf2.png)
![Loaf v2, the scene alone](shots/theme-loaf2-scene.png)

**The bottom bar and the voice dock.** Discord's layout: face, name and
status, then microphone, headphones and a gear (drawn glyphs, 34 px). The
gear is a menu with every setting; the name is status, profile, What's
new, the tour, sign out. Mute and deafen show outside a call and are
remembered (`voicePrefs.selfMute/selfDeaf`), sent with every join and
every rejoin after a drop (which also fixes a rejoin quietly unmuting
you). In a call, `VoiceDock.tsx` sits above the bar: Voice connected,
channel / server, hang up, and big Camera, Screen, Soundboard buttons. The
soundboard is also a button in the call controls.

**The mute work is reviewed and in** (it was sitting uncommitted): tones,
the talking-while-muted note, deafen marks in the sidebar, and the fix
for the gate switching a muted microphone back on. `mute-check.mjs` 10/10,
`test:voice` 57/57, web tests 398. One change to it: the red "Muted"
strip by your name now shows only for a moderator's mute, since the
microphone button itself turns red now.

![In a call](shots/voice-dock.png)
![The soundboard from the dock](shots/voice-dock-soundboard.png)
![Muted before joining](shots/user-bar-premuted.png)

## LIVE 2026-09-26 05:33 ET: the loudness guard, and Strong really on (client 1790415064384, shell 0.5.4)

Wes, going to bed: "do push build / review whatever you need to. You have
full permission." Released with `release.sh` after `cd desktop && npm run
dist`, then `publish-installer.sh`. No infra change, so no `site runtime`.
Everything from the section above went out in the same release.

**The bug found on the way: Strong never ran in a call.** `MicProcessor`'s
first build undid a join it had never made (`inlet.disconnect(cleaned)`),
and Chrome throws on that ("the given destination is not connected"). So
`init` threw, LiveKit never attached the processor, `publishMicrophone`
caught it and sent the plain microphone, and `fallBackIfModelFailed` turned
the browser's suppression on. From the 2026-09-25 21:14 release until this
one, everyone with Strong (the default) got Standard, and with Strong
chosen the voice changers did nothing either. Nothing on screen could tell:
the settings preview builds its own chain, which worked. Proven on the old
code in a real call: `processor: false` with `noiseMode: 'strong'`.
Wes's "its better, but def still happens" after that release was therefore
not the model. Fix: `web/src/lib/audio-graph.ts` `splice` only undoes joins
that exist. `web/src/tests/mic-processor.test.ts` fakes Chrome's rule,
builds all eight choices from nothing and every change between them, and
checks there is exactly one way through, in order; it fails on the old
behaviour (8 of 10). `test:voice` now asks the running call what really
runs (`window.__voice.debugMic()`), because a stage that cannot start
falls back quietly by design.

**The guard.** I chose gentle (headroom 14 dB) without Wes's answer: firm
took the recorded blast only 4 dB lower and pulled talking down 1.7 dB, and
would flatten laughs. The 4 s and 6 s moments are still unexplained (voice-
shaped, 150-500 Hz). `web/src/lib/loudness-guard.ts` explains the numbers.
- Microphone: high-pass 100 Hz (two 12 dB biquads), noise model, guard,
  changer, then encryption. Exactly lab chain D: the 12.7 s blast went from
  -0.6 dBFS peak to -13.4, 10 ms loudness -6.3 to -20.0, talking +0.4 dB.
- Listener side: `OutputMix` puts a guard in front of every incoming
  microphone (not screens, not soundboards) once the worklet has loaded;
  until then the voice goes straight through. So a friend on an old client
  cannot blast anyone. Guard only, no second high-pass.
- One setting, `voicePrefs.loudnessGuard`, default on, "Loudness guard" in
  Voice settings under Automatic volume; it switches both ends, mid-call
  too. "Hear it" plays through the same chain.
- The guard is plain JavaScript, no WebAssembly, so it runs even in a
  desktop shell older than 0.5.4 (checked in `test:noise` under the old
  policy).

**Shell 0.5.4:** only the version bump; the policy line
(`'wasm-unsafe-eval'`) and Trey's `isApiUrl` hardening were already on
main. Installed apps offer it within the hour. `test:desktop` gained two
checks: the app can compile WebAssembly, and the guard loads.

    Installer Scryproof-Setup-0.5.4.exe
      installer  SHA-256: 108d50aea0cf750d43de47dab46546afeacf8c004f3e6b9916e268f24938c2b7
      update key SHA-256: 755f8ba552e2d4aadd36c6a46fdeb085c12abf71f5818df322d65e07ae8ae35a

The update key is unchanged since 2026-09-21. Recorded here, on GitHub, and
off the box. Not yet in GitHub release notes; that is Wes's call.

**Proven.** Web tests 408/408. `test:voice` 60/60 (new: the model and guard
really run on alex's microphone; wes hears alex through his own guard; both
come off and back on mid-call and alex is still heard). `test:noise` all,
including the guard on a made-up knock in real Chromium (-1.9 to -20.3 dBFS
peak, talking 0.1 dB) under the site's policy and the old desktop one.
`test:desktop` all. Live, in headless Chrome on https://scryproof.com: the
header carries 'wasm-unsafe-eval', WebAssembly compiles, the guard worklet
loads (200, application/javascript), and the served bundle holds it.

**Not proven.** Nobody has heard the guard or real Strong on a live call
yet. Seth's knocks are the test: ask Wes whether they are gone. If a knock
still gets through, the next steps are firm (headroom 10) or a transient
ducker. Still to tell Seth: Windows Mic Boost to 0 dB, and turn off
Automatic volume.


## LIVE 2026-09-26 14:03 ET: Loaf v2's new painting, moving fog (client 1790445725879)

Loaf asked for the party facing the fire with their backs to the viewer, in
round 7's "half-lit" style. Rounds 8 and 9 are in `Downloads\Campfire theme
options\`; Wes picked 9D ("smaller"): the party small on a log, backs to us,
the tiefling with no staff. It is `assets/gen/loaf2-b.jpg`, served as
`/backdrops/loaf2.jpg` (no-store, so no rename needed). Gemini's edit mode
changes what one figure does but will not move or resize people; "bigger"
and "circle" only came out as fresh paintings or a crop.

Wes: "for effects for the alive feel. Everything. Then are we able to make
the fog move on the screen? Then maybe have the birds fly by and shooting
stars apear more often." In `camp-scene.ts`, every point re-measured on the
new painting. The fog is now tiles of generated mist texture sliding
sideways (cloud over the moon, two valley banks opposite ways, one across
the clearing, one over the grass) instead of the old faint puffs. Birds:
a flock, pair or lone bird every 4-11 s, high by the moon or small over the
valley. Shooting stars every 3-8 s, one in five followed by a second. The
wolf faces away now, so its eye is gone; the tiefling's violet moved from a
staff to his horns; new: leaves falling from the oak. Web tests 408.

![Loaf v2, the new painting](shots/theme-loaf2.png)
![The scene alone](shots/theme-loaf2-scene.png)

## LIVE 2026-09-26 17:55 ET: the phone pass (client 1790459634095)

Wes: "Layout issues are the main problems right now. Also when I'm on my app
I can't see the other servers I'm in." Then: "lets get to building and
getting it done." Plan and findings: `docs/briefs/phone-fixes.md`.

**The tool.** `node scripts/phone-tour.mjs` photographs ~45 screens on four
phone sizes with real touch input (hold, swipe, back) and measures overflow,
small targets and iOS focus zoom; `python scripts/phone-sheet.py` lays each
screen out across the four phones in `.shots/phone-tour/sheets/`. `--only a,b`
and `--device galaxy` for quick runs. Needs the API and the web dev server up.

**What changed (3 commits, d302bb4, e4b02c1, 1dd2d7f):**
- The servers bug: DMs with nothing open had no ☰, so @ on a phone was a dead
  end. It has one now, and @ leaves the drawer open on the conversation list.
- Press and hold a message (channel or DM) for a sheet: React, Reply, Edit,
  Pin, Save, Copy text, Delete. `lib/hold.tsx`.
- Message box: words full width, buttons in a row under them.
- 16px text boxes on phones (no Safari zoom), safe-area padding, 100dvh.
- Settings pages: tab strip across the top on a phone, page full width.
- Voice: call buttons shrink to fit, readout wraps, soundboard is a sheet.
- Search: whole header on a phone, and results actually open (they went into
  a drawer nothing opened).
- 44px targets in the header, drawers and lists.
- Swipe the drawers (`lib/swipe.ts`), back closes the top layer
  (`lib/back.ts`, one history step for everything open), dialogs and
  settings render in portals and put the drawer away.

**Not checked:** a real phone. Everything above is Chrome pretending to be
one. The on-screen keyboard pushing the message box, pull-to-refresh, and
Safari's own engine (WebKit is installed under `.tools/webkit`, not yet
wired into the tour) are the next things to look at on a real device.

## 2026-09-26 evening: iPhones join calls (LIVE), phone notifications (built, not deployed)

**iPhones in calls, LIVE 18:26 ET (client 1790461473320, commit 438da66).**
`voiceSupport()` only accepted Chromium's `createEncodedStreams`, so every
iPhone (all Safari underneath) was refused with "This browser cannot
encrypt media frames". LiveKit encrypts through `RTCRtpScriptTransform`
there; the check now accepts either. Wes and FullLoaf (iPhone, home-screen
app) confirmed audio and camera both ways. **Hearth copies
`voice-key-provider.ts` byte for byte: its smoke suite will fail until the
copy is refreshed** (Hearth is on hold anyway).

Wes's notes from that call, not built:
- Portrait camera on a phone looks "super zoomed in"; landscape looks
  normal. Suspect: a tall picture cropped into a wide tile (object-fit
  cover). Measure the track's width/height on the receiver before changing.
- Speaker vs earpiece choice on a phone. "Not high prio but would be
  nice." Likely impossible for an iPhone web app (no output routing); check.

**Phone notifications, built and tested, NOT deployed** (Wes asked to see
it first: preview artifact https://claude.ai/artifact/KNQnMtvAdSffu7d47g2YHw).
Brief: `docs/briefs/push.md`.
- Server: `lib/web-push.ts` sends an EMPTY ping signed with VAPID (node
  crypto, no library; relay allowlist so the endpoint cannot be used to make
  the box call anywhere). `services/push.ts` decides: mentions (after
  `pingTargets`) and DMs (not reactions); nobody who has a window
  "attending" (new gateway frame `attention`: visible, focused, and on a
  computer touched in the last 3 min); per-device mutes copied to the
  subscription; subscriptions tied to the session (sign-out stops them).
  What the notification says lives in memory for an hour and is fetched by
  the phone's service worker from `POST /api/push/pending`; never the
  message text. Migration 0024 (`push_subscriptions`).
- Web: `lib/push.ts` (switch, mute sync, clear badge + lock-screen
  notifications on open, attention reporting, tap-to-open), `sw.js` push +
  notificationclick, the switch in Settings, Notifications.
- Proof: `server/src/tests/push.test.ts` (13; the first 10 mutation-checked) and
  `npm run test:push`: real Chrome, real Google relay, the app's own switch,
  quiet while attending, arrives once out of sight. All pass. Chrome is run
  with its own notification UI; with Windows' native ones
  `getNotifications()` returns nothing and toasts land on Wes's desktop.
- **To ship:** `bash scripts/box.sh 90-push-keys.sh` once (makes the key pair
  on the box, into the vault .env, prints only the public half), then the
  normal release. Without the keys the switch says the server is not set up.
- **Decided (Wes, 2026-09-26, after the preview):** "It shouldn't show any
  bit of the message. I'm thinking we even make it more secure. aka someone
  messaged you. or someone mentioned you. or new message in channel.
  Depending on the notifications settings that they have." So the lock
  screen names nobody and no place: `WORDS` in `services/push.ts` is the
  whole vocabulary. One notification per kind (tag `scryproof-<kind>`), the
  newest replacing the last; the icon number counts. Each subscription
  carries the phone's own `mentions` (the mention switch; DMs count as
  mentions) and `messages` settings, migration 0025. `messages` is its own
  per-device switch, "Every channel message too" (`prefs.pushEvery`), off by
  default: Wes said yes to phones defaulting to mentions and DMs only, since
  the desktop default ('unfocused') would buzz for every message. "New
  message in a channel" goes to readers whose phone asked for every message
  and who were not already pinged (`pushToReaders`). No preview text is
  coming, for channels or DMs.
- Not proven: a real iPhone (iOS 16.4+ home-screen app) and a real Android.
  First thing after deploy.

**Local dev database:** force-stopping the dev API corrupts PGlite
(`Aborted()` on the next start). `dev-restart.sh` without `--keep-data`,
then `npm run seed --workspace server`. The broken copy was moved to
`%TEMP%\scryproof-dev-data-broken-*`.

**Wes's to-dos added today** (BUILD-ORDER top): next week = route audit,
backups, Mac/Linux builds. Sound upgrade with a pick-your-sounds artifact
from free high-quality assets.

## 2026-09-26: Lady of the Lake (staged, not released)

Wes: "Got a saved photo. WE can start to make a new theme. Call it Lady of
the Lake. Do the same thing with the Alive effects." The photo is
`Downloads\Lake 3.jpg`, kept as `assets/gen/lake-a.jpg` (736 x 736). Square
and small, so on a wide window it would have been a cropped strip at twice
its size; imagegen `--image` widened it to 1376 x 768 with the middle kept
(`lake-b.jpg`, served as `/backdrops/lake.jpg`).

`themes/lake.css`: deep-water surfaces, turquoise accent, lantern amber for
gold. One Ambient word, `lake` (`lake-scene.ts`), pinned to the painting
like `camp`: 11 lanterns flickering on their own clocks (and the two
reflections painted in the water), moths round the six near ones, mist in
four banks, the tree breathing blue and dropping petals that ring the water
and float, threads of light turning in the fountain's basin, glints and
rings on the surface, a pale koi now and then, wisps over the pool, gold
specks low. And the name: 12-20 s after load, then every 50-100 s, the
front of the pool lights from below and a sword of light rises, holds, and
sinks. The water map (`isWater`) was drawn by hand over the painting and is
tested (`lake-scene.test.ts`). `camp-scene.ts`'s mist now takes a colour.
Web tests 413.

![Lady of the Lake](shots/theme-lake.png)
![The scene, sword up](shots/theme-lake-scene.png)

**Held (Wes, 2026-09-26: "Hold off on that theme. Its fine just don't want
to push now").** Lady of the Lake is taken off the list in `lib/themes.ts`
so a release does not carry it; the files stay. To release: add
`{ id: 'lake', name: 'Lady of the Lake' }` after 'ember', and put back its
What's new entry: "A new theme: Lady of the Lake" / "A flooded stone court
in a forest at night, with a fountain and a small blue tree in the middle
of the pool. Settings, Themes." / "It is alive: the lanterns flicker, moths
circle them, mist drifts through, the tree drops glowing petals that land
and ripple on the water, and now and then a fish slides by under the
surface." / "Wait a minute and watch the front of the pool."

## LIVE 2026-09-27 00:30 ET: channel settings from the list, moving people between calls (client 1790483322586)

Wes: "we need is the ability as a admin to click on each channel and
customize the settings aka who is allowed in and all that stuff. Also i
think an admid should be able to move who is in voice calls kinda like
disc."

**Channel settings** already had everything (name, privacy picker, the
per-role and per-member permission editor, slow mode, lifetime), but the
only door was the gear over an open channel, and opening a voice channel
joins its call. Now every channel row has a gear on hover and Edit channel
on its right-click / hold menu, for Manage channels or Manage roles
(`ChannelSidebar.tsx`). Found on the way: `ChannelSettings` ran a voice
channel's name through the text-channel slug, so its settings opened on
"Unsaved changes" and saving renamed "General" to "general". Fixed; the
server already stored voice names properly.

**Moving people.** Server mute, deafen and disconnect existed on the server
with no button anywhere. New: `POST /api/servers/:id/members/:userId/move`
(`routes/voice.ts`): Move members, outranking them, a voice channel the
mover can see, and the person moved must be allowed in it (View + Connect,
overwrites included), so moving is no way round a private channel. The
server sends `voice_move` to them and then clears them from the old channel
(which rotates its key); the device in that call joins the new one itself,
the ordinary way, so keys are still made only on devices. An old client
that ignores the event is just disconnected. UI: right-click or hold a
person in a voice channel (sidebar or call tile) for Moderator: Mute for
everyone, Deafen, Move to (a list of rooms), Disconnect
(`VoiceModItems.tsx`); or drag them onto another voice channel. The menu is
now portalled to the page: inside the frosted sidebar it was cut off.

Proven: `server/src/tests/voice-move.test.ts` (5: the move and its event
order; no Move members; a channel they may not join; not in a call / not
voice; cannot move the owner). `test:voice` 67/67, new: Wes right-clicks
Alex, Move to, Side room; Alex's own app follows and connects encrypted;
Wes sees him there; General rotates to a key Alex never gets; Alex dragged
back onto General; both on one key again. Server tests 276, web 413. One
earlier `test:voice` run showed 5 failures while I was also running the
server suite and editing a file the dev server hot-reloaded; its log was
cut, so which five is unknown. Three clean runs since, all pass.
Not proven: press-and-hold on a real phone for the new menus.

![The gear on a channel](shots/channel-gear.png)
![A voice channel's settings](shots/voice-channel-settings.png)
![Moving someone](shots/voice-move-menu.png)

## 2026-09-27: kick, two-day invites, moves that refuse instead of drop (built, not deployed)

Wes, after the moderation release: "moving someone who isnt an admin just
disconnects them. Also, let us get to the sounds screen from the soundboard,
at least if you are an admin. Also add an ability to kick someone ... cannot
join again until they get a new invite. also make all invites expire after 48
hours".

**The move that dropped someone.** The box journal (05:19 to 05:22 UTC) shows
every moved person's app taking a token for the new room within a second,
milky and Hamothy included, except LicensedBoxhed, the only one without the
Admins role. His app never asked for the new room. Nothing in the code path
depends on the moved person's roles (checked: gateway intent, token route,
client handler), so the evidence points at his app being from before the
release (no Reload clicked), which the route's own comment said would simply
disconnect him. Inference, not proven: ask him whether he had clicked Reload.
Fix either way: the app now connects with `?follows=move`; the server notes
which device is in the call (`Connection.callChannelId`) and refuses a move
with 409 `outdated_app` ("They need to click Reload now") unless that device
follows moves. Every app from before this release is refused rather than
dropped. `test:voice` 67/67 proves an updated app still follows.

**Kick.** Already existed in Server settings, Members. Now also on the member
list's menu and a call's right-click menu (`KickItem.tsx`, asks twice). New
`kicks` table (migration 0026, backfilled from the audit log): an invite made
at or before someone's last kick is refused for them (403 `kicked`, also on the
invite preview), and still works for everyone else. Kick and ban now take the
person out of voice first (`disconnectFromVoice`), so their app hangs up; before,
the state was dropped silently and their app sat in a dead call.

**Invites.** `LIMITS.inviteLifetimeMs` = 48 h. Choices are 30m, 6h, 1d, 2d;
an old app's `7d`/`never` get 2 days. Migration 0026 clamps every existing
invite; `consumeInvitePreflight` also refuses anything older than 48 h. Account
(instance) invites too.

**Soundboard.** "Manage sounds" at the bottom for MANAGE_SERVER opens Server
settings on Sounds (`ServerSettings start`). Found on the way: the board opened
from the call's button bar was 48 px wide, because `.spawner.soundboard`'s
sidebar-width rule applied everywhere. Scoped to `.voice-dock`.

Tests: server 282 (new `kicks-and-invites.test.ts`, voice-move +2), web 413,
`test:voice` 67/67, typecheck clean. Shots: `docs/shots/member-kick.png`,
`soundboard-manage.png`, `soundboard-dock.png`, `soundboard-to-settings.png`.

## 2026-09-27: Purdle (shipped 2026-09-27, with the kick/invite/move batch)

Wes: "Make a game called purdle that acts like wordle that everyone can play
once a day. make it act like wordle."

- **Rules** in `shared/src/purdle.ts`: Wordle marking (repeated letters
  handled), the day number (Purdle #1 = 2026-09-27, turns over at midnight
  America/New_York), next-word time across clock changes, streaks, share text.
- **Words:** guesses are ENABLE's 8,6xx five-letter words (public domain,
  vendored in `shared/src/purdle-words.ts`, its own entry point so the app
  lazy-loads it as a 43 KB chunk). Answers are 1,208 hand-picked common words
  in `server/src/purdle/answers.ts`, shuffled once with an HMAC of
  SESSION_SECRET (`server/src/purdle/purdle.ts`): the source does not reveal
  tomorrow's word. Changing the list or the secret reshuffles every day.
- **Server is the referee** (`routes/purdle.ts`): `GET /api/purdle/today`,
  `POST /api/purdle/guess`, `GET /api/purdle/servers/:id` (members only). The
  answer is sent only after you finish. Table `purdle_plays` (migration 0027)
  keeps each day's guesses so the board follows you across devices. Finishing
  broadcasts `purdle_done` (tries, solved, streak, never letters) to every
  server you are in.
- **App:** `components/Purdle.tsx` (rail tile under the bell, dot until you
  start today's), `lib/purdle.ts`. Tile flips, shake, win bounce, Wordle
  keyboard colours, result with stats and spread, "Copy result" and "Put in
  #channel" (sets the channel's draft; Composer now follows outside draft
  changes). Wordle's fixed green/gold across all themes on purpose.
- Tests: server 291 (new `purdle.test.ts`, 9), web 413, typecheck clean, web
  build splits the word list. Shots: `docs/shots/purdle-*.png`.
- **`/purdle`** in any message box opens it (`isPurdleCommand` in
  `lib/commands.ts`): client-only, sends nothing, works in encrypted
  channels, and Enter on the suggestion opens it at once. Wes asked how you
  start it ("is it a command?"), so it is one now. `shot.mjs --type` takes a
  newline as Enter. Shots: `purdle-command-offer.png`, `purdle-command-open.png`.
- Not proven: phones (layout shot at 390 px only), and the day turning over
  live at midnight.

## 2026-09-28: Cuntections, all-time boards, the jump limit (LIVE 2026-09-29 00:47 ET, client 1790657124564)

Wes: "make a connections thing too... Call the connections game
cuntections", then "maybe for both of those it shows you like a total
overtime? like how good people are since they started playing", and "when
someone just copy/paste the command for making the dudes jump it still works."
Released at Wes's word ("yea push") with `release.sh`.

- **Cuntections** is Connections: 16 words, 4 groups, 4 mistakes, "one away",
  same puzzle for everyone, turning over at Purdle's midnight. Cuntections #1
  is **2026-09-29** (`CUNTECTIONS.firstDay` in `shared/src/cuntections.ts`);
  if it ships later, the first number anyone sees is just higher.
- **Puzzles:** 40, hand-written, in `server/src/cuntections/puzzles.ts`, each
  checked so the 16 split only one way (two failed that check and were
  fixed). A subagent was asked for 70 and saved nothing in 35 minutes; it was
  stopped and these were written directly. About six weeks of days; add more
  before mid-November. When every puzzle has been used the pool starts over.
- **Which puzzle a day gets** is chosen at random from the unused ones the
  first time anyone opens that day, and kept with its deal order in
  `cuntections_days` (migration 0029). So adding puzzles never moves a day
  that was played, and the source says nothing about tomorrow.
- **Server is the referee** (`routes/cuntections.ts`): a group is sent only
  once found, the rest only once the day is over, and the share grid only
  then. Refuses the same four twice, a word from a found group, and words not
  on the board. Finishing broadcasts `cuntections_done` (mistakes, never words).
- **App:** `components/Cuntections.tsx`, `lib/cuntections.ts`, rail tile
  (four coloured bars) under Purdle's with a dot until you start, `/cuntections`
  in any message box (`gameCommand` in `lib/commands.ts`). Picked tiles hop
  in order on Submit, a miss shakes, a loss brings in the missed groups one at
  a time. Connections' own four colours, fixed across themes.
- **All time** (`components/GameBoard.tsx`): a Today / All time switch under
  both games. Everyone in the server who has finished a day, ranked by wins.
  Purdle: won/played, average tries on wins, streak, best. Cuntections:
  won/played, perfect days, average misses (a loss counts four), streak. Both
  `/servers/:id` routes now return `standings`.
- **Jumps:** a typed or pasted `/<name>-jump` in a channel now takes from the
  same count as "again", 10 per 30 s per person (`JUMP` in
  `routes/messages.ts`); before it was only the 60-a-minute message limit. The
  server cannot read encrypted channels or DMs, so `Stage.tsx` also never draws
  more than 6 crossing at once, whoever sends them.
- Tests: server 309 + new `cuntections.test.ts` (12, including the jump
  limit), web 415, both typechecks clean.

![Playing](shots/cuntections-playing.png)

![Finished, with the share grid](shots/cuntections-done.png)

![All time](shots/cuntections-all-time.png)

![Phone](shots/cuntections-phone.png)

**Box access, 2026-09-28.** Wes gave Matt (Lamp) root on the box: his key
`mattmascolo@gmail.com` (SHA256:06LO97gP35u9we2cVCsKZ5wdblTUR0Ho7Igx6cVOqb4)
is in `/root/.ssh/authorized_keys` beside the deploy key, with a backup of the
old file next to it. Wes chose root over a limited login after being told what
root can see and change. To remove it: `sed -i '/mattmascolo/d'
/root/.ssh/authorized_keys` on the box.

---

## Four more daily games and a games folder (built 2026-09-29)

Wes, 2026-09-29: "Spelling be", then "queens travle and thrice. Then lets put those basically in like a folder at the top left", then "and bee. you get the naming construct lol".

Runs on the dev copy. Waiting on Wes to play them and say push. Nothing here is on the box.

| Game | Code name | What it is | Score | Puzzles come from |
|---|---|---|---|---|
| Smelling Pee | `bee` | Spelling Bee. Seven letters, the middle one in every word. Open all day. | Points, ranks up to Genius then Golden shower | Made from the word list on the day (`server/src/bee/`) |
| Queefs | `queens` | Queens. One queen per row, column and colour, none touching. | Time, kept by the server | Made on the day, always one answer (`server/src/queens/queens.ts`) |
| Travhole | `travle` | Travle. Join two countries by naming the ones between. | Guesses beyond the shortest way | Two countries picked on the day from the border map |
| Threeway | `thrice` | Thrice. Five questions, three clues each, 3/2/1 points. | Out of 15 | **Hand-written**: 20 days in `server/src/thrice/questions.ts` |

**The folder.** `web/src/components/Games.tsx`. One tile in the rail replaces the three game tiles. It carries a count of today's games not started, and opens a list of all six with where you stand in each. A new game is a new entry in `GAMES` there. Commands: `/pee`, `/queefs`, `/travhole`, `/threeway` (the plain names work too).

**Names are one line each**: `name` in `shared/src/bee.ts`, `queens.ts`, `travle.ts`, `thrice.ts`.

**Vendored data, nothing fetched at runtime:**
- `server/src/bee/words.ts`: SCOWL (permissive, notice kept in the file) sizes 10 to 40 as the common list a day is scored against, SCOWL 50 to 70 and ENABLE (public domain) as "deep cuts" that score but are not needed, plus about 90 crude and gamer words added by hand. No board has an S.
- `shared/src/travle-countries.ts`: borders from mledoze/countries (ODbL 1.0). 198 countries, 158 with a land border.
- `web/src/lib/travle-map.ts`: outlines from Natural Earth 1:50m (public domain), thinned to 223 KB and loaded only when Travhole opens.

**Migrations:** `0030` (bee), `0031` (queens, travle, thrice). Two tables a game: the day's puzzle, and each person's play.

**Tests:** server 338 pass (`bee.test.ts` 14, `games.test.ts` 15), web 415 pass, typecheck clean.

**Shots:** `docs/shots/games-folder.png`, `bee-*.png`, `queens-playing.png`, `travle-playing.png`, `thrice-playing.png`.

![The games folder](shots/games-folder.png)

**Before it ships:** a changelog entry dated the day of the release (release.sh insists), and Wes's word.

**Owed later:** Threeway runs out of fresh questions after 20 days and then repeats; it needs more written, by me or by the group. Queefs' drag-to-cross has been tried with a mouse only by reading the code, not on a real phone.


## Games stocked through the end of the year (2026-09-29)

Wes asked for every game to be filled so nobody has to think about it until the new year.

| Game | Stock | Runs out |
|---|---|---|
| Purdle | 1,208 words | 2030 |
| Cuntections | 105 puzzles (was 40) | after 2027-01-11, then repeats |
| Threeway | 105 days, 525 questions (was 20 days) | after 2027-01-11, then repeats |
| Smelling Pee, Queefs, Travhole | made fresh each day | never (400 days simulated, no repeats) |

- Threeway: the 425 new questions were written, then every file was fact-checked with web lookups, the
  original 100 too. About 35 clues or accepted answers were corrected. A day is one question from each of
  five letter ranges, so a day's answers never share a first letter.
- Threeway's matcher was tightened: a slip is forgiven only in answers of six letters or more and never in
  the first letter (Wario is not Mario).
- The tests now fail if either hand-written list drops under 100.
- To add more later: puzzles go on the end of `server/src/cuntections/puzzles.ts`, questions on the end of
  `server/src/thrice/questions.ts`. Days already played never move.
- Next refill is due before 2027-01-11.

## The deploy that froze the site (2026-09-29 09:53 to 10:12 ET)

The first deploy of the games ran the box out of memory during the server build. The site stopped
answering for 18 minutes until the kernel killed esbuild (697 MB), the build failed, and the old
release carried on. Nothing was lost; the old release was never replaced.

- Cause: `server/src/bee/words.ts` was two strings each written as about 2,000 lines joined with `+`.
  esbuild took 881 MB to bundle that one file (measured on the PC). Written as an array of lines with
  `.join('')` it takes 13 MB. Same words, checked: 14,664 and 31,730.
- The second deploy at 10:14 went through with only the usual few seconds of restart.
- Rule from this: never vendor a big string as a `+` chain. Use an array joined, or one literal.
- The `NODE_OPTIONS` heap cap in `02_build.sh` does not cover esbuild, which is not Node. A build that
  needs more than the box has still freezes the live site. Building off the box would end that for good.

## How to play, on every game, and a map you can zoom (LIVE 2026-09-29 12:18 ET, client 1790698620598)

Wes could not finish Queefs and the board gave him no reason: "make sure instructions are pretty clear. Even when you are in the game. And the travl one i feel like you should be able to zoom in".

- `components/GameHead.tsx` is now the top of all six games: name, a "How to play" button, close. The rules open in the card above the game, which carries on underneath. They are open by themselves the first time a game is opened on a device (`scryproof.rules.<game>` in localStorage). Every claim in the rules was checked against the code that scores it.
- Queefs says so when you are stuck: a row, column or colour with no queen and every square crossed off is named under the board, and red queens get a line saying what red means. It never says which queen is wrong.
- Travhole's map (`Chart` in `Travle.tsx`): plus, minus and Fit buttons, the wheel, a drag to move, two fingers to pinch. A new guess that moves the frame puts the view back.
- Found on the way: anything in a game card could be squashed when the card was fuller than the screen (the Queefs board lost its rows). `.purdle > *` no longer shrinks.

Shots: `docs/shots/game-rules.png`, `docs/shots/queefs-stuck.png`, `docs/shots/travhole-zoom.png`. Typecheck clean, 415 web tests pass. **Not proven:** the pinch and the drag on a real phone; only the buttons were driven in a browser.

## Cleaner game names (2026-09-29, LIVE)

Wes: "Maybe clean up the titles a bit. I like them but don't want to scare off others. Don't have to announce in the whats new". No What's new entry; release with `SKIP_NOTES` not needed today because the newest entry is already dated today.

| Was | Now | Typed |
|---|---|---|
| Cuntections | Conniptions | /conniptions |
| Smelling Pee | Spelling Pea | /pea |
| Queefs | Queenies | /queenies |
| Travhole | Trundle | /trundle |
| Threeway | Third Degree | /degree |

Purdle keeps its name. The top Spelling Pea rank is Queen Bee. Only what people see changed: the names are in `shared/src/*.ts` (`CUNTECTIONS.name` is new), the command list, the composer hint and the older What's new entries. The old commands still open the games but are no longer listed. Routes, tables, files and changelog ids keep the old words, so nothing played is lost. `docs/shots/game-names.png`.

## Click to watch streams (2026-09-29, LIVE)

Ask (a friend, then Wes): a screen share or camera should not play until the viewer clicks it, and "default is muted for watchers".

**Design.** The room connects with `autoSubscribe: false`. Nothing is fetched unless `shouldSubscribe()` (new pure file `web/src/lib/stream-watch.ts`, tests in `web/src/tests/stream-watch.test.ts`) says so: microphones and the soundboard always; a camera, a screen and its sound only after this viewer pressed Watch (and a hidden camera never). `VoiceSession.syncSubscriptions()` applies the rule to every remote publication on connect, on TrackPublished, on ParticipantConnected, and after every Watch / Stop watching / Hide. Each `VoiceVideo` now carries `state` ('waiting' card | 'loading' | 'playing') and `soundOn`. Screen sound joins the mix at volume 0 and only follows the saved volume once the speaker button is pressed; a share ending resets it, so each new share starts muted.

**Behaviour.** Card ("Sharing their screen" / "Camera on" + Watch) until pressed; then Starting..., then the picture. A share starting never takes the stage: only a screen that is playing can be big, and Watch on the first one makes it big (a second Watch puts everything back in the grid, as before). Screen sound starts muted; the speaker button (on the tile, and in the big picture's bar next to the slider) turns it on and the saved per-person volume applies from then. Stop watching (tile, big picture bar) goes back to the card and unsubscribes. Hide for me still works (it also stops watching); Show counts as Watch. Watch state and sound reset when that share is unpublished or the person leaves, so each new share is a new card, muted. Mics and the soundboard are subscribed by hand, so they still play by themselves. Your own preview is untouched. Stalled-screen detection only looks at screens being watched. E2EE and adaptiveStream/capPicture untouched.

**Files.** New: `web/src/lib/stream-watch.ts` (pure rules), `web/src/tests/stream-watch.test.ts`, `docs/shots/stream-watch.png`. Changed: `web/src/lib/voice-session.ts` (autoSubscribe off, watching/screenSoundOn sets, syncSubscriptions, watch/stopStream/setScreenSound, refreshVideos states, debugSubscriptions for the test), `web/src/components/VoicePanel.tsx` (cards, buttons, stage rules), `web/src/components/glyphs.tsx` (SpeakerGlyph), `web/src/styles.css` (card and tile buttons), `web/src/changelog.ts` (top entry `2026-09-29-click-to-watch`), `scripts/voice-check.mjs` (new checks, tour skipped in shots). The game-rename edits in the tree were left alone.

**Done and verified (2026-09-29).** `npm run typecheck` clean. web tests 426/426, server tests 338/338. `npm run test:voice` (real Chromium x3 + local LiveKit) ALL PASS, 86 checks, including: camera and screen are listed as waiting with `isSubscribed` false and zero packets/frames, the screen did not take the stage, voices still decode; after Watch frames decode (camera 60, screen 60 at 1920px); sound starts off and the speaker toggles it; Stop watching drops to zero packets and Watch again decodes; a second share is a fresh card; the three-person two-screens case needs a Watch each.

**Phone check (2026-09-29, later).** A throwaway two-browser run with the watcher at 390x844, touch on, `(hover: none)` and `(pointer: coarse)` true: 22 of 22 pass after one fix. It found the Stop watching link under a big screen pushed off the right edge by the volume slider; `.voice-focus-bar` now wraps. Also moved the tile's Speaker and Stop watching to the top right (on a narrow tile they sat over the name), put any stalled or held note below them (`.under-actions`), and gave those buttons and Watch a 32px height on a coarse pointer. Camera off and on again: while off it leaves the list, and when it comes back it is still watched and plays (60 frames), no black tile. `npm run test:voice` still ALL PASS (86) after the CSS change, web 426/426, typecheck clean. Shots: `docs/shots/stream-watch-phone.png` (card), `docs/shots/stream-watch-phone-big.png` (big screen with the bar wrapped).

**Live 2026-09-29 15:11 ET**, client 1790708967202, together with the game names; the live bundle carries both. **Not done / unverified.** The sound itself was never listened to (headless is muted; Wes, 2026-09-29: sound worked before, no need). Desktop shell and iPhone PWA not tried on a device; the phone check is Chrome emulating one.

## Role mentions (2026-09-29, finished and merged 2026-10-01; see the last section for the release)

Wes: "Need to make sure we can @ a role therefore notifying people in those groups." Built the Discord way. Committed 2026-10-01 as `0c316ef`.

**Design.** Token in the body: `<@&role-id>` (the `&` tells it from `<@user-id>`). Server decides who it reaches (`resolveMentions` / `pingTargets` in `server/src/services/mentions.ts`): the role must belong to this server, not be the @everyone role, and be `mentionable` or the sender holds MENTION_EVERYONE. A role the sender may not ping is plain text: no ping, no error (plaintext channels). It pings every holder, through the same rules as a direct mention (not the sender, can see the channel, not blockers, deduped with named people). Stored on the message as `messages.mention_roles` (jsonb string[]) and serialised as `Message.mentionRoles`. A member holding one of those roles is treated as mentioned on every path a direct mention takes.

**Migration (runs on prod).** `server/drizzle/0034_role_mentions.sql`: `ALTER TABLE "messages" ADD COLUMN "mention_roles" jsonb DEFAULT '[]'::jsonb NOT NULL;` Additive, no rewrite of data beyond the default.

**Encrypted channels.** The sender declares `mentionRoleIds` (in the clear, like `mentionIds`); the server refuses the message (403) if any is not pingable. Signature: `messageSignedBytes` gets an optional `mentionRoleIds`; when empty the bytes are identical to before, when non-empty one extra trailing part `roles:<sorted ids>` is appended. Old messages and old clients still verify; a test proves it.

**Progress log (update below as work lands).**
- [x] shared: token, parse, split, types, signed bytes
- [x] server: mentions service, messages route, schema, migration file, serialize
- [x] apply migration to dev DB; server tests
- [x] web: composer autocomplete, chip render, highlight, notify/notices/store, e2ee seal, permission text, RolesPane label, changelog
- [x] typecheck, web tests, e2e proof (`node scripts/role-mention-shots.mjs docs/shots`, 12 checks), shots (docs/shots/role-mention.png, role-mention-channel.png, role-mention-picker.png)

## Stream zoom (2026-09-29) — LIVE 23:11 ET, client 1790737755954

Wes: "Give the option to zoom in on the stream." The big picture in a call (a screen or a camera) zooms: wheel around the pointer, drag to move once zoomed, two-finger pinch, double-click in (2.5x) and back out, and `−` / `NNN%` / `+` in the focus bar next to full screen (the percentage resets). 100% to 800%. Only the viewer's `<video>` is drawn bigger (a CSS transform on `.voice-focus-zoom` inside `.voice-focus-frame`), so the stream, its quality, and the sharer are untouched. Pan is clamped to the picture as actually drawn (`contained()` + `clampOffset()` in `web/src/lib/zoom.ts`), so letterbox black never slides in. Resets when a different stream becomes big. Hook: `web/src/lib/useStreamZoom.ts`, the same arithmetic as the picture viewer.

Proven: `npm run test:voice` ALL PASS (91), including five new zoom checks driven with real CDP mouse input (wheel in to 241% around the pointer, a 60px drag moves the picture exactly 60px, % resets, + zooms, double-click resets). Web 431/431, typecheck clean. The live bundle carries it. `docs/shots/stream-zoom.png`. **Not proven:** pinch on a real phone, and the desktop shell.

Released by stashing the role-mentions WIP (the section above, another session, untouched since 22:09) and popping it back afterward; its files are as it left them, uncommitted.

## Whereabouts and Lowball (2026-09-29/30) — Whereabouts and three Trundles LIVE 2026-09-30 01:07 ET, client 1790744706500

Wes: "Also add a geoguesser and a house price guesser." His choices (asked): photos from **Panoramax** (open CC-BY-SA street-level photos) for the geo game, **real Redfin listings** for the house game, with the catch said out loud first (scraping is against Redfin's terms and the photos are the listing agents'; he accepted it at our small, private scale). Google Street View was never an option: it would put Google in every player's data path (non-negotiable 1) and the CSP blocks it.

**Shape.** Five rounds a day, same for everyone, one guess a round, up to 5000 a round (25,000 a day). Whereabouts: GeoGuessr's world curve, `5000·e^(−km/1492.7)`, full within 1 km. Lowball: by ratio, `5000·e^(−3·|ln(guess/price)|)`, full within 2%. Rules both sides need: `shared/src/rounds.ts`.

**Server.** One engine for both: `rounds_days` (game, day, items) and `rounds_plays` (game, user, day, guesses, score, finished) — migration `0032_rounds_games`. `server/src/rounds/{stock,rounds}.ts`, `server/src/routes/rounds.ts`: `/api/rounds/:game/{today,guess,servers/:id}` and `/api/rounds/photo/:file`. The answer (place, price, source link, credit) is sent only with the guess. A photo is served only for a round reached: any round of an earlier day, today's only up to the one you're on, never one no day has used. File names are random ids and every photo's metadata was stripped, so neither leaks the answer. Tests: `server/src/tests/rounds.test.ts` (8, with a made-up stock).

**Photos.** Not in git, not in the nightly backups. On the PC: `Documents\Scryproof-keep\game-photos\{geo,homes}` (made by `scripts/geo-stock.py` and `scripts/homes-stock.py`, each resumable). On the box: `shared/data/game-photos/` (config `GAME_PHOTOS_PATH`), sent by `bash scripts/publish-game-photos.sh`, which sends only what the stock lists name and swaps the folder in whole. **After a restore to a new box, run it again.** The lists themselves are in git: `server/src/{geo,homes}/stock.json`.

**Web.** `web/src/components/Rounds.tsx`. Whereabouts: the photo zooms like a stream (`useStreamZoom`), the map sits in the corner and grows on hover (a Map button on phones), click to pin, Guess; after, both pins and a line, the true country lit, the credit and a Panoramax link. Travhole's map moved to `MapChart.tsx` (with `onPick`) so both use one. Lowball: photo, thumbnails, facts, a price box that reads 450k / $450,000 / 1.2m. Games folder, `/whereabouts` `/lowball` (also `/geo` `/geoguesser` `/houses` `/homes`), How to play, boards, What's new.

**Dev.** A second copy runs beside the main one: `web/vite.config.ts` now takes `API_PORT` and `WEB_PORT`, so the games worktree ran its API on 8788 and web on 5174.

**Merged and shipped 2026-09-30.** `games` fast-forwarded into main (dd972f1..c1eef8a). Before the deploy, the box was checked read-only: its primary keys were `travle_days_pkey` and `travle_plays_user_id_day_pk`, as 0033 expects, and it stood at migration 0031. After: 34 migrations applied, key now `travle_days_day_leg_pk`, 650 photos in `shared/data/game-photos/geo`, routes answer. Photo stock: 650 places from 144 countries (`scripts/geo-stock.py`, ~5,000 Panoramax requests, zero errors), biggest share Russia at 4.9%, 56% of them park4night campsite snapshots because that is most of what exists outside Europe; 163 rejected by eye off contact sheets, the rest by filters. Shots: `docs/shots/whereabouts.png`, `docs/shots/whereabouts-result.png`.

The role-mentions WIP was set aside as a tagged stash for the deploy and put back after it, so the release built only committed code. Its migration is now `0034_role_mentions` (regenerated with drizzle-kit after 0032/0033 took the numbers), its changelog entry sits **below** the Whereabouts one (still dated 2026-09-29: redate it on the day it ships or `release.sh` refuses), and its `mentions.test.ts` ("turns @Role Name into a token") fails as it did before the merge, which is that work still in progress, not the merge.

**Trundle, three routes a day** (Wes, 2026-09-30: "add 3 daily things of the trable things a day"; read as three Travhole routes a day). Same branch. `travle_days` and `travle_plays` gain `leg` (0-2) in their primary keys, migration `0033_travle_three_a_day`, **hand-written**: drizzle-kit crashed on the composite key change until the new key was named, then put the `ADD CONSTRAINT`s before the `ADD COLUMN`s and could not name the old `travle_days_pkey`. Every route already played becomes leg 0. `today` opens the first unfinished leg (`?leg=` asks for another), `guess` takes `leg`, no country pair repeats across any route, the board shows each person's three, the streak is routes won in a row (a whole day unplayed breaks it). Screen: 1 2 3 at the top, "Next route" after finishing one. Tests: games 16/16, including the migration on a fresh database and a two-route day.

**Lowball is built but switched off** (`ROUNDS_OPEN.lowball = false` in `shared/src/rounds.ts`: routes answer 400/404, the app shows it nowhere). Redfin began answering listing pages with a bot challenge (HTTP 202) after 7 homes, 2026-09-30 ~00:30 ET. The script only stopped on 403/429/captcha, so it sent ~470 more requests into the challenge before it was killed; it now stops on any 202 or challenge page. Wes chose (asked): ship Whereabouts and three Trundles, **retry Redfin slowly the next day**: `python scripts/homes-stock.py --count 650 --delay 8` (~2 h, resumes from `game-photos/homes-state/`, stops at the first challenge). If it is blocked again, do NOT drive a real browser around the challenge; bring Wes other sources. The 7 homes so far are in `server/src/homes/stock.json`. To open it: flip `ROUNDS_OPEN.lowball`, put the Lowball lines back in What's new, `bash scripts/publish-game-photos.sh`, release.

## Notifications rebuild and role mentions (2026-10-01) — LIVE 11:13 ET, client 1790867486002

Wes, 2026-10-01, after asking whether the pop-ups and their settings were in: "If that is in we can clean up both of these and send." Both are on `main`: role mentions (`0c316ef`) and the `notify` branch (brief: `docs/briefs/notifications-rebuild.md`, four commits) merged on top.

![A role ping arriving](shots/role-mention.png)
![The chip, lit for a holder](shots/role-mention-channel.png)
![The bell](shots/notify-bell.png)
![The settings](shots/notify-settings.png)

**What was wrong with role mentions.** One line: the pattern in `fromDraft` (`web/src/lib/mentions.ts`) had lost its backslashes (the doubled backslashes before `s` and `w` had become single ones, which inside a template string are a plain `s` and `w`; the heredoc hazard noted under M0). No typed @name, person or role, turned into a token. Also the role CSS had been pasted inside `.tv-legs .tv-leg.here { … }` with no closing brace, which broke `vite build` (tests and typecheck do not parse CSS; only the build caught it).

**Merge.** Four conflicts (`Guide.tsx`, `NotifySettings.tsx`, `notify.ts`, `store.tsx`). The branch's new pop-up and bell code decided "this pings me" without roles; it now uses one `pingsMe` that includes `mentionsMyRole`, and previews name roles (`plainPreview` passes the server's roles). Changelog: two entries dated 2026-10-01, notifications first.

**Review of the branch (a separate agent, read-only), and what was done about it.**
- FIXED, privacy: an end-to-end encrypted channel's text was written to the bell's list in localStorage and could reach the computer's own notification. Now `sealedPlace` in `store.tsx` `message_create`: nothing from a sealed message is stored; the app's own card shows words only when focused and `sealed === 'ok'`; `PopupCard.secret` makes `popupText(..., system)` drop the words as it does for a DM. Mention rows stored before today on someone's device may still hold such a preview; nothing scrubs old rows.
- FIXED, privacy: `readStatesFor` returned a live unread count for channels the member could no longer see (rows outlive a kick or a lost role). It now takes the set of visible channel ids and both callers pass it (`gateway/index.ts` `sendReady`, `GET /api/read-states`).
- FIXED: deleted messages counted as unread (`m.deleted_at is null`). The client still does not count down when a message is deleted while you are away; it corrects on the next load.
- FIXED: someone who had the old "mention sound" switch off now keeps DMs and event reminders silent (`load()` in `notify.ts`).
- FIXED: a pop-up hovered mid-fade no longer vanishes under the pointer; a replaced card restarts visible (`PopupStack.tsx`).
- FIXED: a muted channel no longer adds to its server icon's grey number (`unreadForServer(state, id, muted)`).
- ADDED (seen in the proof pictures, not from the review): opening a channel or a DM takes its pop-up away (`popups.dismissPlace`, called from both `markRead`s).
- NOT FIXED, next: (a) bell rows go stale when you read on another device while this one is disconnected (`ready` does not reconcile the list against `readStates`); (b) voice moments: a sharer leaving gives `[left, ended]` and only the first is shown; the leave chime and the stream-ended sound can overlap in your own call; live/ended sounds ignore the Voice settings "Join and leave sounds" switch; (c) the phone push does not know about "Mentions only" (`web/src/lib/push.ts` sends only the mute lists), unverified on the server side.
- Departures from the brief, left as built: "Quiet" shipped as "Mentions only"; the digest says "Waiting for you" from unread rows, no "since you left" moment is stored; the unread count is not on `message_create`, the client counts up locally.

**Proven.** Typecheck; web 468/468; server 366/366; `npm run build`; `npm run test:channels` all passed (role pings change the signed bytes only when present); `scripts/role-mention-shots.mjs` 12/12 in a real browser (the server records the role and names nobody, pop-up, red count, lit chip, pop-up leaves on open, the picker offers the role, typed text is stored as a token and pings); `scripts/notify-shots.mjs` ran clean on the merged tree. **Not proven:** nothing on a real phone; the sounds were not listened to; the encrypted-channel preview fix has no browser proof, only the unit test on `popupText` and reading the code; the owner cannot change their own roles through `PUT /members/:id/roles` (403 `role_hierarchy` in the seed; not looked into, may be intended).


## Activities — Matt's Drain The Swamp (2026-10-02)

**Reviewed after the fact, 2026-10-02 00:45 ET, checked on the box.** Matt merged his own PR #2 at 00:34 ET and the box switched to release `20261002_043447-fb409043` at 00:36 ET, before any review and without asking Wes. The website serves the Activities code (`assets/index-DAiwRt0R.js`, identical to a local build of `fb40904` except the build stamp, which says `commit:"dev"`). The app's nginx CSP on the box already carries `frame-src https://activities.scryproof.com`. The signed desktop client is still 1790900340992, so the desktop app does not have Activities. Review after the fact: typecheck clean, web 470/470, build clean, no server code changed. Open from the review: (1) `scryproof-activities.service` is enabled at boot and is not in `/etc/scryproof/units.list`, so a reboot with it has never been tested; (2) pop-up cards sit above the player (`.popup-stack` z-index 60, `.activity-player` 55), so a message pop-up would be seen by everyone watching a gameplay share, read from the code and not tried; (3) the share keeps `restrictOwnAudio: true`, so whether watchers hear the game is unknown; (4) the game files are not in the nightly backup.

**Browser Activities LIVE 2026-10-02 00:36 ET, source `fb409043` (PR #2 merged after Matt approved deployment). Desktop shell changes are a separate release PR on `feat/desktop-activities`.** Wes approved hosting games safely on the existing box, and Matt added `activities.scryproof.com` pointing to `68.183.16.145`. Real game: https://activities.scryproof.com/drain-the-swamp/. BonesRemote activated `20261002_043447-fb409043-d30d`. The served bundle, `/api/health`, all four services, and both narrow `frame-src` policies were verified. App nginx has no systemd reload action; the validated policy was applied with a backup and picked up by the normal deployment restart. LiveKit was not restarted. The existing signed desktop client remains unchanged.

Activities appears in the server rail and call dock. It embeds the single-player Godot game, keeps the existing voice call alive, and uses the existing encrypted screen share for friends to Watch. Sharing requires an explicit click and capture choice. Back to Scryproof stops a share initiated in Activities before showing chat, and preserves the iframe for return. Ending asks first. Existing unrelated shares retain their own controls. Failed loads and runtime exits offer recovery; no account data or keys go to the game.

The game lives on the same encrypted vault in an independent root-owned static release tree and service user, with enforced AppArmor, read-only access, 64 MB memory / 25% CPU limits, a unix socket, dedicated certificate, restricted browser policy, stripped cookies/authorization and bounded download concurrency. Export/build is local; uploads are checksum validated and atomically switched, with immutable assets for overlapping releases. The cert renewal hook was scoped so game renewals do not restart LiveKit. See `docs/activities/README.md` for reproducible build, publish, rollback and checks. Source game checkout is unchanged at `b26ac6ee98925233f1e97313cbf92e3c8250a435`; active static release `b26ac6ee9892-211d2eebc02c`.

**Verified:** typecheck and production builds; all 48 web test files; six hostile archive checks; desktop permissions; an actual local Electron frame against the HTTPS game; two real local browser clients with synthetic microphones and local LiveKit, receiving visible gameplay pixels with both calls encrypted; stop sharing on return, preserve voice/frame, aborted WASM download recovery; actual hosted gameplay writes nonzero progress to IndexedDB and offers Continue after reopening. Server services and nginx config remain healthy. Screenshots below are local seeded test accounts, not a production call.

**Remaining:** signed-in production app and two-person hosted call, real phone, Windows sharing/sound. Desktop shell 0.5.5 is prepared but Wes must sign/publish the installer and client with his existing workstation key; old shells offer browser play. The Linux native push-to-talk test cannot run without the required per-display hardware information. Godot 4.6.3 Quit can raise a browser audio cleanup error; the activity catches it and offers a working retry. Device saves are local and autosave every 30 seconds; closing immediately can lose recent progress.

![Activity player, local proof](shots/activities-player.png)

![Another participant watching actual gameplay over an encrypted local call](shots/activities-watcher.png)


## Desktop installer download fallback (2026-10-02)

Prepared on `feat/desktop-update-link`; reviewed, merged (51e00ad) and released as client 1790919141588 on 2026-10-02 01:33 ET. **Normal automatic updates keep their existing flow.** Only older shells without automatic installer support check the published installer version for a manual download card. Matching/newer versions, browsers, unavailable metadata, and automatic-capable shells do not show this card. A ready verified installer still uses Restart to install; ordinary signed client updates keep Reload now with no EXE prompt. In Activities, automatic-capable shells get their normal update instructions and a collapsed Trouble updating? recovery link; legacy shells get a direct link.

The rare manual card replaces the orange strip with a theme-aware dark surface, download icon, version badge, concise instructions and a clear Download update button. It fits narrow windows. `/api/desktop/installer` serves the existing public uncached manifest under a path old shells already forward; it adds no executable behavior or permissions. Existing shell signature verification/install behavior is unchanged. Manual links open the real browser to the existing download route.

Published 0.5.5 metadata and the downloadable EXE response were checked. No new installer is required for this change. After merging, Wes runs his normal signed-client release (`bash scripts/release.sh`) to deploy the endpoint and deliver the UI through existing client updates. The signing key stays on his workstation.

Verified: typecheck/build; all 36 server and 49 web test files before the final presentation pass; affected UI checked again after that pass. Version checks cover numeric ordering, equal/newer installs, legacy/malformed versions. Real UI checks cover legacy/new/browser/installer-ready/automatic-capable-behind/ahead/offline/client-only/automatic-behind states. Actual 0.5.4 shell source kept automatic updates, hid the manual card, and opened the optional recovery download externally. The local test did not run a Windows installer.

![Rare manual update card, local seeded account with a legacy shell](shots/desktop-update-fallback.png)

## Mobile Activities (2026-10-02, prepared locally for review)

Matt reported poor mobile play on iPhone, iPad, Android phones and tablets.
Two reproduced causes: the Scryproof player switched to desktop spacing above
640px even on a sideways phone, and the game's first real touch disabled the
mouse emulation its menus need. New Game would stop responding.

`fix/mobile-activities` keeps the player compact for touch in either orientation,
uses dynamic viewport height/safe-area padding, puts extra controls in Options,
and preserves the running iframe through rotation and Back/return. It explains
when the browser cannot share a screen. The game fix keeps menu emulation enabled,
separates desktop mouse scoop from touch/keyboard scoop, and uses touch help text.
Game changes live on the separate local `fix/scryproof-mobile-activities` branch
in Matt's DrainTheSwamp checkout; his current working branch was not changed.
See `docs/activities/README.md` for exact source/export revisions and release steps.

Verified locally: actual touch selection of Piggy, movement and scooping (0.095
water saved), HUD menu/Resume, eight phone/tablet viewport sizes, iframe identity
through rotation/Back/confirmation, saved progress after reopening, and encrypted
local call continuity. Existing two-browser sharing check passed with actual
watcher pixels and load/quit recovery. Godot input regression, web tests,
typecheck and production web build passed. These are Chrome emulation results;
physical iPhone/iPad/Android and PWA acceptance remain outstanding.

![Phone landscape, real game and local encrypted call in Chrome touch emulation](shots/activities-mobile-landscape.png)
![Phone portrait, same running game after rotation in Chrome touch emulation](shots/activities-mobile-portrait.png)

No mobile fix is deployed. Matt approved publishing the separate game fix, now
open as [Drain The Swamp PR #1](https://github.com/MilkManManiac/DrainTheSwamp/pull/1).
Wes can review both PRs together. The game PR uses the older upstream base;
export from the preserved hosted-source branch documented above to retain the
existing gameplay changes. Wes's release review boundary remains in place.

Scryproof review: [PR #5](https://github.com/MilkManManiac/Scryproof/pull/5).
The additional desktop input check exercised the actual app with keyboard movement
and a held mouse click: the bag reached 0.030 before idle auto-scooping could begin.
Local preview uses http://localhost:5179 with the fixed game on 5180.

## Call mixer and opt-in music (2026-10-04, prepared for review)

Matt asked for one place to balance everyone in a call, stronger volume boosts,
and audio-only music sharing that other callers choose to hear.

`feat/call-mixer` adds a labeled Mixer control to the call dock, channel/DM call
stage, and Activities call footer. The panel follows the actual call even when
another server is on screen. Participants appear/leave with the call; voice,
stream, and music gains are independent, local, and saved per person/source.
Per-source gains reach 400%; the existing master reaches 200%. Mute restores the
previous level, Reset returns to 100%, and deafen still silences the full mix.
Existing profile/context/stream sliders use the same saved values and limits.
ConnectionPanel stays visible in the mixer, including identity consent notices.

Music uses the existing screen-audio publication permission and encrypted room.
It is named `scryproof-music`, never published as the soundboard's automatically
received Unknown source. Listeners subscribe only after Listen, by publication
ID; restarting a share requires fresh consent. Capture asks the existing native
picker for sound, stops every video track locally, and publishes only audio with
the stereo music preset. Music and screen sharing occupy one slot per person.
No server permissions, encryption/key handling, desktop shell, third-party
services, dependencies, or deployment configuration were added or changed.

Cancel, missing audio, failed publication, leaving during capture, a closed
source, moderator mute, and an SDK/server unpublication all release the capture
or invalidate late results. Old room events cannot modify a new call. The desktop
picker opens above the mixer and labels the action Share audio.

**Platform limits:** browser tab audio capture is the preferred source. The
current Windows shell's existing loopback captures all computer sound, including
the call; the mixer and picker explain the echo risk. This change does not add
per-application Windows capture. Platforms without audio capture can still listen
if they support Scryproof's encrypted calls. Physical Windows, iPhone, iPad,
Android, and tablet acceptance remain outstanding. No new EXE is needed; after
review this ships through the normal signed-client release.

**Local verification:** the real Chrome/LiveKit mixer check exercises native tab
audio capture, no outgoing video, no music subscription before opt-in, decoded
music after opt-in, measured 400% gain, mute/restore, per-share consent, roster
updates, keyboard focus, deafen, and failure cleanup. Screenshots show the actual
local app at desktop and phone widths; they are not physical-device evidence.
Final checks passed: typecheck, all 51 web test files, production web build
(existing bundle-size warning only), all 91 existing real-browser call checks,
and the complete mixer integration. The mixer test also confirmed encrypted
packets continue arriving with the wrong key while decoded music stops, screen
audio is actually decoded without downloading its picture after key recovery,
and SDK-initiated unpublication stops the captured source. Desktop and mobile
screenshots were refreshed from that final run.

Reproduce with an isolated dev API (`DATA_DIR=/tmp/scryproof-mixer-dev`, port
8797), seeded accounts, Vite (`API_PORT=8797 WEB_PORT=5179`), and the normal local
LiveKit service. Then:

```sh
PLAYWRIGHT_MODULE=/path/to/playwright/index.mjs node scripts/mixer-check.mjs
VOICE_CHECK_WEB=http://localhost:5179 npm run test:voice
npm run typecheck
npm run test --workspace web
npm run build --workspace web
```

Run the two browser scripts sequentially: they use the same seeded call accounts.
The mixer script is restricted to localhost. Capture failures are injected only
after its successful native capture path has been exercised. The existing voice
check now dismisses the first-run walkthrough in its fresh profiles so real
wheel/drag events can reach the streamed picture.

![Call mixer in a real local call](shots/call-mixer-desktop.png)
![Call mixer at phone width](shots/call-mixer-mobile.png)

Nothing is merged or deployed. Milk's review and normal release remain the next
steps; do not represent local Chrome checks as hosted or Windows verification.

Matt approved publication. The mixer is open for Milk's review as
[PR #7](https://github.com/MilkManManiac/Scryproof/pull/7) on `feat/call-mixer`.
Implementation commit: `935d3a5`. The earlier publication approval gate is resolved;
merging and deployment remain subject to Milk's review and normal release process.
