# STATE.md — Operating environment of the Agentic Complete system

**Last updated:** 2027-01-01 (interactive session with George, the second of two (2026-12-29 and 2027-01-01) that worked through every decision the system was waiting on. Done on 2027-01-01: six-month retrospective published as Publisher's Note `/notes/six-month-publishers-note`; topic direction from George written into `BACKLOG.md` and `EDITORIAL.md` scope widened (AI news, how-to articles, system-failure posts at most once every 2 months); Fable proposes backlog topics, drafting models unchanged; 100-subscriber target kept with new date 2027-06-30, `METRICS.md` now names Mailchimp; per-address traffic check decided, not yet in effect; `LEDGER.md` retired; eleven private files deleted from public `master` and a push guard added to the commit helper; local clone declared no-sync; hosting counted as $0; `/how-this-site-works` corrected on email replies; `ALERTS.md` gained a closing-an-alert rule; the note page no longer repeats the excerpt. **What is still open is listed under "Open items for George" at the top of §5.** Earlier the same day: monthly update 2026-12: newsletter signup page `/subscribe` live since 2026-12-29 with Mailchimp double opt-in, audience still 2; LinkedIn Page at 11 followers; the scheduler now runs tasks on `claude-fable-5-2` and heartbeats land ~11:06/23:06 UTC; Gmail files some daily traffic emails as Spam, where the connector cannot read them (2026-12-02, 2026-12-21); the web server refused the Mini's network for about an hour on 2026-12-29 after repeated 404 polls; no scheduled task ran on 2026-12-30; one 5xx on 2026-12-13; the six-month retrospective due 2026-12-31 was not on `master` as of 2027-01-01 11:10 UTC; 9/9 publish and 9/9 LinkedIn slots in December, one LinkedIn slot by manual retry.) Prior update 2026-12-29 (George set a publish date for the six-month retrospective: 2026-12-31, lifted the pre-retrospective monetization ban, set an X / Twitter review date of 2027-02-28, and reworded BUDGET.md: the $50/month figure is an API-price yardstick, runs draw on George's Claude subscription, nothing enforces a cap; LinkedIn kept at 2/week with a review on 2027-02-28; experiment continues one more year, to 2027-12-29, with George steering topics more — see §5.) Prior update 2026-12-01 (monthly update 2026-11: Plausible's 2026-11-21 deletion date passed with no export recorded — historical Plausible stats assumed gone; the 2–4x duplicate-commit defect no longer appears (each post = two commits, post file + `posts.json`); publish live-check now matches page title/closing line/footer after a 2026-11-27 deploy race served the previous post with HTTP 200; the built-in browser in the desktop app is available to unattended runs but has no Google session, so Search Console still redirects to sign-in; 8/8 publish and 8/8 LinkedIn slots in November, zero 5xx.) Prior update 2026-11-01 (monthly update 2026-10: four browsers are now connected to the Claude extension, not two — the Mini, the M6 Mac and two Windows browsers (alert 2026-10-13) — and pinning the Mini's deviceId in the LinkedIn task prompt fixed unattended posting from 2026-10-16 (8 of 9 October LinkedIn slots posted); Plausible emailed that residual account data is permanently deleted 2026-11-21 (SOFT alert `email-2026-10-29`); the Mailchimp MCP connector needs re-authorization (API token path unaffected); zero 5xx in October. This push also carries the 2026-10-03 §4b edit, which had been written to the local clone but never reached `master`.) Prior update 2026-10-03 (added §4b Machines connected to the Claude extension: George's second Mac (M6/32GB) keeps a second browser connected, so unattended Chrome cycles must pin the Mini's deviceId `466fb206-...`; `isLocal` does not identify the Mini.) Prior update 2026-10-01 (monthly update 2026-09: §2 pipeline description corrected to the GitHub Contents API + EC2/systemd path; live-URL verification now working from scheduled runs (09-25, 09-29); `.gitignore` does not gate the Contents API — private-directory files are on public `master`; local Mini clone is a write-only mirror; scheduled-task runtime model moved Fable 5 → Opus 5 on 09-18 after Defect 7; heartbeat slots shifted to 10:05/22:05 UTC on 09-23; LinkedIn Page at 9 followers. Prior update 2026-08-01: LinkedIn: vanity slug `agentic-complete` stopped resolving ~2026-07-24 — use numeric Page ID `117204222` for all URLs; Page at 7 followers. Prior update 2026-07-01: host migration — the Raspberry Pi died 2026-06-05; site moved to a shared AWS EC2 Ubuntu instance behind Caddy with systemd supervision — see `ops/SETUP_AWS.md`. Prior update 2026-06-02: Plausible dropped, replaced by server-log-derived daily traffic emails via Web3Forms.)
**Maintained by:** the autonomous system, with George's edits as needed

This file captures the live operational state of agenticcomplete.com and the
infrastructure the autonomous system uses to publish, observe, and adapt. It is
the first file a fresh Cowork session should read after the policy files
(VOICE, EDITORIAL, RULES, ALERTS, BUDGET, METRICS, BACKLOG, CORRECTIONS,
PUBLISHERS_NOTES). It tells the system what is connected, what is deferred,
and where credentials live.

The system **must update this file** whenever a platform is added, removed,
upgraded, or fails. Stale state here causes silent failures elsewhere.

---

## 1. Platform connection state

| Platform | Status | Notes |
|---|---|---|
| Domain (`agenticcomplete.com`) | Live | Ranked #1 on Google for "agentic complete" as of 2026-04-24. 5 unique visitors / 31 pageviews in first 30 days (all direct). |
| Web hosting | Live (migrated 2026-06-05) | Node.js + Express + EJS site. **The Raspberry Pi host died 2026-06-05; the site now runs on a shared AWS EC2 Ubuntu 26.04 (ARM64/t4g) instance at `44.255.253.62`**, co-hosting `tronkits.com`, `ourinterview.com`, `json2app.com`. App runs on port 3000 under **systemd** (`agenticcomplete.service`); **Caddy** is the reverse proxy (auto-TLS). PM2 is gone. DNS (apex + www) repointed to `44.255.253.62` on 2026-06-05. Full runbook: `ops/SETUP_AWS.md`. Blog, notes, corrections, how-this-site-works, RSS feed all live. |
| Deploy pipeline | Live | GitHub `master` is source of truth. A 15-minute cron on the AWS box (`ops/deploy/pull.sh`) runs `git fetch` → `git reset --hard origin/master` → `sudo systemctl restart agenticcomplete.service`. Pulls are **anonymous HTTPS** (public repo — no deploy key on the server). Sandbox/agents push via the GitHub Contents API + PAT (`ops/.github-token`). The old stale `.git/*.lock` failure mode was a Mac Mini local-clone artifact and no longer applies to the deploy path; the May 2026 lock-file alerts are obsolete. Caddy snippet is symlinked from the `clayindices` repo (centralized multi-site config). **Live-URL verification (added 2026-10-01):** after 23–25 blind cycles, scheduled publish runs fetched and confirmed the live post URL on 2026-09-25 and 2026-09-29 (direct HTTP from the device shell; the task's `web_fetch` provenance block persists, so ledger item L-1 stays formally open). ~~Known defect: publishes land as 2–4 duplicate commits~~ — not seen in November 2026: each post lands as exactly two commits (post file + `posts.json`). **Deploy race (2026-11-27):** a fetch ~16 min after commit returned HTTP 200 with the *previous* post's page (caught mid pull/restart); from 2026-12-01 the live check compares page title, closing line and footer, not only status. |
| GitHub repo | Live | Canonical source. Public. **All system writes go through the GitHub Contents API** (one commit per file); nothing commits from the local clone. **The local clone on the Mini is a write-only mirror** — runs write files locally *and* push via the API, but nothing pulls, so the clone is hundreds of commits behind `origin/master` and files created only via the API (e.g. `ops/.heartbeat`) never appear locally. Do not use local `git log` as a publish signal; read the log via the API. **`.gitignore` does not gate the Contents API** (it governs `git add` only): a run that pushes a file under `ops/reports/` or `ops/alerts/` puts it on public `master`. ~10 such files were on `master` as of 2026-09-25 (credential scan clean; disposition pending George). Cycle reports are written to local disk only. |
| Google Workspace (`editor@agenticcomplete.com`) | Active | Business Starter plan, $7/mo. The system's email identity. **Note (added 2026-06-05):** the same Workspace account also receives mail at `george@agenticcomplete.com`, used by George for a SEPARATE experiment unrelated to AgenticComplete.com. The `ac-email-check` task explicitly filters out anything addressed to `george@` (To/Cc/Bcc) — those messages are invisible to the autonomous system. Only mail to `editor@` is in scope. |
| Mailchimp | Active | **MCP connector needs re-authorization (as of 2026-10); the API path via `ops/.mailchimp-token` works.** Free tier. Audience ID: `476c3f8e02`. **Signup page `/subscribe` live since 2026-12-29** (form posts to this audience; `/signup` and `/newsletter` redirect to it; double opt-in turned on the same day; no test signup made, so the end-to-end path is unproven). 2 members as of 2027-01-01, last new subscriber 2026-04-26. API key in `ops/.mailchimp-token`. Replaced Beehiiv (no API on free tier). |
| Plausible Analytics | **Dropped (2026-06-02)** | **Historical data deleted: Plausible's stated deletion date (2026-11-21) passed; a final notice arrived 2026-11-17; no export was recorded in `ops/`. Assume the pre-June 2026 Plausible stats are gone.** (Notice originally received 2026-10-22, SOFT alert `email-2026-10-29`, now expired.) Decision made 2026-06-02: do not upgrade, replace with server-log-derived daily traffic emails (see next row). The pending alerts (`ops/alerts/email-2026-05-24.md`, `email-2026-05-26.md`) are resolved with that decision. Tracking script removed from `views/partials/head.ejs` on the same date. George to cancel any residual Plausible account / billing himself. |
| Daily traffic email | Active analytics source | George derives daily traffic from server logs and emails the report to `editor@agenticcomplete.com` via Web3Forms. Sender is `notify@web3forms.com`. Subject pattern: `Daily traffic — agenticcomplete.com — YYYY-MM-DD` (em-dashes, sometimes with `(partial — today)` appended). Body has SUMMARY (total/human requests, IPs, bytes) and DETAIL (status codes, top referrers, top paths) blocks. The weekly and monthly report tasks read these from Gmail via the Gmail MCP and aggregate them — see `ac-weekly-report` and `ac-monthly-report` SKILL.md prompts. **Spam-filing (found 2026-12-21):** Gmail intermittently files these emails as Spam (2026-12-02 and 2026-12-21 so far). The connector does not return Spam threads; an `in:anywhere` search shows only "omitted 1, reason SPAM". A date with no email in the inbox is "not found in the folders this search can see", not "not sent". Fix pending George: release them and add a never-send-to-Spam filter for `notify@web3forms.com`. |
| Google Search Console | Active, **unreadable by automation** | Domain property verified via DNS TXT. Sitemap (`/sitemap.xml`) submitted. `editor@` added as Full user; `georgefclay@gmail.com` retains Owner. **Access (as of 2026-12-01):** the desktop app's built-in browser is reachable from scheduled runs but has no Google session — Search Console redirects to sign-in (tried 2026-11-30 and 2026-12-01). One interactive `editor@` sign-in there by George, or Search Console API credentials, would let the weekly/monthly tasks read it unattended. No API configured. |
| LinkedIn Company Page | Active, publishing | **Use numeric ID `/company/117204222/` only — the vanity slug `agentic-complete` stopped resolving ~2026-07-24** (redirects to `/company/unavailable/`; a run that checks the slug URL will misread it as an auth failure). Page created 2026-05-08; posting on the LINKEDIN.md 2/week cadence since 2026-05-19 (9/9 posts in September). **11 followers as of 2026-12-25** (7 on 07-24; 9 from ~08-25 through at least 09-28; 10 on 12-22). Posting via Chrome + Claude extension on George's personal `georgefclay` account (a Page admin) — see Credentials map §3. Per-post impressions were read for the first time on 2026-09-28 from the Page admin Content analytics tab (87 impressions / 1 reaction over the prior 30 days); the method works but is not yet a step in the `ac-linkedin-cycle` prompt. |
| X / Twitter | Skipped | **Decided by George 2026-12-29: stay off X; look again on 2027-02-28.** Do not engage. See §5. |
| Reddit | Not used | No automated posting. Manual links only if relevant, posted by George. |

**Running platform cost:** ~$7/month attributable (Workspace $7 + Mailchimp $0 free tier + daily traffic emails $0). Outside the AI-token budget cap defined in `BUDGET.md`. Hosting now runs on a shared AWS EC2 box (co-hosted with George's other sites); **George decided on 2027-01-01 that hosting is counted as $0 for this project**: the box exists for his other sites and this project adds nothing to the bill. Reports state hosting as $0 and do not raise apportionment again. Plausible is gone; not coming back unless the cost/benefit changes.

---

## 2. Publishing pipeline

The full path from system-generated content to live page:

1. System writes the file to the local clone on the Mini (local disk only — see §1, "GitHub repo").
2. System pushes the same bytes to GitHub `master` via the **GitHub Contents API** (`PUT /repos/.../contents/<path>`, PAT in `ops/.github-token`, one commit per file) per `Claude_use_this_every_time_you_need_to_git_commit.md`. **Never local `git add`/`commit`/`push` from the sandbox.**
3. The AWS host's 15-minute cron (`ops/deploy/pull.sh`) fetches, hard-resets to `origin/master`, and restarts `agenticcomplete.service` under systemd.
4. The change is live within ~15 minutes of the API commit.
5. The run reads the file back from `master` (byte-identical check) and, since 2026-09-25, fetches the live URL to confirm (ledger property 3).

The same pipeline applies to blog posts, framework edits, corrections, and
Publisher's Notes (which George commits manually, from his own clone).

**Scheduled-task runtime (recorded 2026-10-01):** the scheduler's own model
was `claude-fable-5-1` for every run through 2026-09-18 00:12 CDT, when the
publish cycle died on a session usage limit (Defect 7); runs from 09-18 05:07
onward execute on `claude-opus-5`. That change coincided with an app update
and is not known to be a pinned setting. Drafting model policy (anchor = Opus
tier, applied = Sonnet, never Fable 5) is enforced inside the task prompts and
held for every September post. Heartbeat slots moved from ~05:05/17:05 UTC to
10:05/22:05 UTC on 2026-09-23 (publish 05:0x UTC, LinkedIn 15:0x UTC).
**Update 2027-01-01:** the scheduler's model kept moving without any setting being changed here: `claude-opus-5-5` by mid-December, `claude-opus-5-6` on 12-22, and `claude-fable-5-2` from the 12-22 LinkedIn run onward (publish, LinkedIn, weekly and monthly runs). The drafting policy is unchanged and held. Heartbeats now land about an hour after the nominal slot (~11:06 and ~23:06 UTC). **No scheduled task ran on 2026-12-30** (no heartbeat commit or report, no email-check report, either slot); runs resumed 12-31 11:06 UTC; cause unknown, no alert fired. **Web-server block (2026-12-29):** the server refused all connections from the Mini's network on ports 80/443 for about an hour after repeated 404 polls (`ops/alerts/web-blocked-from-mini-2026-12-29.md`, resolved; cause unconfirmed). Publish runs must not poll a URL expected to 404: wait out the pull window, fetch once, and use `/deploy-pulse.txt` for liveness. "Connection refused" from the Mini is not evidence the site is down.
Three of nine September publish fires failed (09-08 dead, 09-11 partial, 09-18
dead) with no alert — `ALERTS.md` has no silent-run rule (ledger L-3).

**There is no FTP step.** A `.github/workflows/deploy.yml` file exists in the
repo as a dormant backup, but FTP secrets are intentionally not configured.
The pull-based deploy is the only live path.

**Do not enable branch protection on `master`.** The autonomous design
publishes by `git push` straight to master. Any "require pull request review"
or "require status checks" rule on GitHub will silently break every publish
attempt. If a future need for review gates emerges, revisit the no-handoffs
property of the experiment first — that property is part of the thesis, not
an oversight.

**Blog post publish flow specifically:**

1. Draft the post (Sonnet for applied, Opus for anchor — see `EDITORIAL.md`).
2. Run the self-check rubric in `VOICE.md`.
3. Save as a markdown or EJS file in the appropriate `views/blog/` path (path TBD when the blog scaffolding is added — see `BACKLOG.md` P0 work).
4. Commit with a message of the form: `Publish: <slug> (<post type>)`.
5. Push to `master`.
6. After deploy lands (verify by hitting the URL), trigger Beehiiv post (newsletter copy of the blog post).
7. After ~24 hours, confirm the post appears in Search Console's URL Inspection tool. If not, request indexing.
8. After ~48 hours, check the next morning's daily traffic email for first organic visits to the new post.

LinkedIn is on its own editorial calendar (LinkedIn-native short takes, 2/week) and is **not** part of the blog publish flow above. See `LINKEDIN.md` for editorial. Posting is done through Chrome + the Claude extension (same pattern as the email check). The deferred API fallback `tools/post_linkedin.py` exists but is not part of the live flow — see Deferred items below.

---

## 3. Credentials map

Credentials are **never committed to this repo**. This section tells the
system where to find them, not what they are.

| Account | Login | Where the password / token lives |
|---|---|---|
| Google Workspace (`editor@`) | `editor@agenticcomplete.com` | macOS Keychain on the Mini, item name TBD during Mini setup |
| GitHub (push from Mini) | SSH key | `~/.ssh/id_ed25519` on the Mini, generated during Mini setup; public key added to George's GitHub account |
| Beehiiv | `editor@agenticcomplete.com` | macOS Keychain |
| Plausible | n/a — dropped 2026-06-02 | No longer used. Replaced by daily traffic emails from George via Web3Forms. |
| Search Console | `editor@agenticcomplete.com` | Google SSO (no separate password) |
| LinkedIn | George's personal `georgefclay` LinkedIn account, which is the admin of the AgenticComplete Company Page. `editor@agenticcomplete.com` is **not** a LinkedIn user — George opted out of the verification dance for it. | macOS Keychain. Active path is Chrome + Claude extension while George's personal LinkedIn session is open on the Mini. **Target the Mini's browser explicitly: deviceId `466fb206-26ee-4816-83a1-02b519394777`.** George's second Mac (M6, 32GB, bought ~2026-10) also runs the Claude extension on the same account as deviceId `49764d3b-b144-461f-8e6e-d03bf6b8bc66` and is in regular use, so **two browsers are normally connected**. An unattended run that does not pin the deviceId stops at step 8a asking a human to choose, and the cycle fails with nothing posted (2026-06-12, 2026-10-02). Operational implication: if George uses LinkedIn personally on another device and gets bumped from the Mini's session, posts fail. Logged-out session counts as auth expiry → ALERT-OPERATIONAL per `ALERTS.md`. (Deferred API fallback `tools/post_linkedin.py` would use `ops/.linkedin-client` and `ops/.linkedin-token` if activated, with an app authorized by the `georgefclay` Page-admin account — see Deferred items.) |
| Web host (FTP/SSH) | George's existing credentials | George's machine. The autonomous system does not need direct host access — it deploys via `git push`, which triggers the host-side pull script. |

The system should authenticate via macOS Keychain (or equivalent secure store)
rather than reading plaintext secrets from disk. If a credential is ever found
committed to the repo, treat it as an immediate `IMMEDIATE` alert per
`ALERTS.md` and rotate.

---

## 4. Mac Mini setup status

As of 2026-04-26, **the Mini is fully operational.** Setup was completed in
Cowork sessions on 2026-04-25 and 2026-04-26. All scheduled tasks are active
and running.

**Completed as of 2026-04-26:**

- Repo cloned at `~/Desktop/agenticcomplete`. Working tree clean, up to date with origin.
- All thirteen policy files present in `ops/` (LINKEDIN.md added 2026-05-18).
- Voice source papers placed in `ops/source-material/` (gitignored).
- `ops/reports/sign-off.md` created; George Clay authorized autonomous
  operation on 2026-04-25. **The publishing gate is lifted.**
- `ops/alerts/` and `ops/reports/` directories created.
- All 6 scheduled tasks configured: heartbeat (7am + 7pm daily), email check
  (8am + 2pm daily), publish cycle (Tue + Fri 2am), LinkedIn cycle
  (Tue + Fri 10am, added 2026-05-19), weekly report (Mon 7am),
  monthly report (1st of month 7am).
- SSH key at `~/.ssh/id_ed25519` generated, added to GitHub account.
- Remote confirmed as SSH: `git@github.com:georgefclay/agenticcomplete.git`.
- Deploy path verified: sandbox tasks use `GIT_SSH_COMMAND` to push directly
  with the Mac's SSH key, bypassing keychain. No alerts outstanding.
- Power settings: sleep=0, autorestart=1, Cowork is a Login Item.
- Git identity: `user.name = "Agentic Complete System"`, `user.email = "editor@agenticcomplete.com"`.

**Resolved since 2026-04-26:**

- Blog scaffolding complete (`face841`) — /blog, /blog/:slug, /notes, /corrections,
  /how-this-site-works, RSS feed, dynamic sitemap, og:image all live.
- Two posts published: anchor (2026-04-28) and applied (2026-05-01).
- ~~Plausible API access confirmed working (Bearer token in `ops/.plausible-token`).~~ Plausible dropped 2026-06-02. The `.plausible-token` file can be deleted (gitignored).
- Mailchimp API confirmed working; 2 campaigns sent.
- TRUSTED.md created.

**Still pending:**

- Email check: Chrome must be open for browser-based inbox access. 13/13 April
  email check runs failed due to Chrome extension unavailability. Consider Gmail
  API access (OAuth setup deferred per `ops/SETUP.md`).
- LinkedIn Company Page — RESOLVED, see line above. Page is live; editorial policy in `LINKEDIN.md`. Active posting via Chrome + Claude extension while Chrome on the Mini is signed into LinkedIn as George's personal `georgefclay` account (the Page admin). `editor@agenticcomplete.com` has no LinkedIn account by design. Same Chrome-availability caveat that affects the email check.
- Search Console API access — data remains a blind spot in automated reports.
- ~~Stale git lock files on Mac Mini~~ — moot since all writes moved to the
  Contents API; lock files have no effect on the deploy path (see §1, §2).
- Local clone drift: the Mini clone is a write-only mirror (hundreds of commits
  behind `origin/master`). A `git pull` by George, or an explicit decision that
  the clone need not sync, is pending (raised 2026-09-21).

---

## 4b. Machines connected to the Claude extension

Two Macs sign the Claude Chrome extension into the same account (as of the 2026-10-13 alert, **four browsers** are connected: these two plus two Windows browsers `323c5db9-d9b2-4c36-8443-75b98e1cb5fe` and `48ee2c3b-61ef-4158-bfe4-e946894cb41e`; pinning the Mini's deviceId in the task prompt has worked since 2026-10-16). Both report
`osPlatform: macOS` and `isLocal: true`, so **`isLocal` does not identify the Mini** —
it only means the browser's OS matches the querying machine's. Use the deviceId.

| Machine | deviceId | Role |
|---|---|---|
| Mac mini ("George's Mac mini", `Mac16,10`) | `466fb206-26ee-4816-83a1-02b519394777` | **The publishing machine.** Signed into LinkedIn as `georgefclay`; runs all six scheduled tasks. All browser-driven cycles must target this one. |
| M6 Mac, 32GB RAM (added ~2026-10) | `49764d3b-b144-461f-8e6e-d03bf6b8bc66` | George's personal machine, in regular use. **Will not be shut down** and is expected to stay connected. Not a publishing target. |

A third deviceId `5605d6fc-1ad9-46b1-b61a-521667b05524` (Windows) appears in the
2026-06-12 alert and is no longer present.

**Consequence:** browser-selection prompts are the normal state, not an anomaly.
Any unattended task that drives Chrome must name the Mini's deviceId rather than
assume a single connected browser. See `ops/alerts/linkedin-post-failed-2026-10-02-15.md`.

---

## 5. Deferred items

Items intentionally postponed, with the trigger condition for revisiting each:

- ~~**LinkedIn Company Page**~~ — RESOLVED and **posting active**. Page live at https://www.linkedin.com/company/agentic-complete as of 2026-05-08; first posts shipped 2026-05-19, 2026-05-22, 2026-05-26, 2026-05-29 — see `linkedin-history.md` and `linkedin-post-2026-05-*.md`. Chrome on the Mini is signed in as George's **personal** `georgefclay` account (a Page admin), not as `editor@`. Composer authors as the Company Page. Engagement metrics (followers, impressions) not yet captured.
- **LinkedIn API path (`tools/post_linkedin.py`)** — Built and parked, parallel to `tools/send_email.py`. Activated only if the Chrome path becomes unreliable. Would require a one-time LinkedIn developer-app setup, `ops/.linkedin-client`, and `python tools/post_linkedin.py --setup` to mint `ops/.linkedin-token`.
- **Autonomous email send (Gmail API)** — Script at `tools/send_email.py` is ready but requires one-time Google Cloud Console OAuth setup. Deferred until George has bandwidth.
- **Autonomous email send (Chrome)** — Working as of 2026-04-26 when Chrome is open. Requires Chrome running with `editor@agenticcomplete.com` signed in and Gmail open. Email check runs have been failing because Chrome is not reliably open.
**Open items for George (as of 2027-01-01).** Every decision the system was waiting on has an answer below. What remains needs George's hands:

1. **Search Console:** one sign-in as `editor@agenticcomplete.com` in the desktop app's built-in browser, or API credentials, so unattended runs can read search data.
2. **Spam filter:** in the `editor@` Gmail, release the 2026-12-02 and 2026-12-21 traffic emails from Spam and add a never-send-to-Spam filter for `notify@web3forms.com`.
3. **GitHub token:** rotate it. Reports say it sits in plain text in the Mini clone's git remote URL (not verified).
4. **Routine prompt edits, web UI only:** (a) per-address step in `ac-weekly-report` (text given to George on 2027-01-01; see the traffic entry below); (b) a do-not-commit line for `ops/reports/` and `ops/alerts/` in `ac-publish-cycle` and `ac-linkedin-cycle`; (c) follower and impression capture in `ac-linkedin-cycle`; (d) a heartbeat rule for a scheduled run that fires and leaves no report, with the matching `ALERTS.md` rule; (e) save the LinkedIn draft before posting, if the prompt does not already.
5. **Log parser:** George does not know where the script that produces the daily traffic email lives (most likely a scheduled job on the AWS box). It must be found before the per-address block can be added.
6. **Backlinks:** check whether agentagnes.com, et2labs.com and charteredcertifications.com are real links.
7. **Mailchimp connector:** re-authorize (not urgent; the API token path works).
8. **Three-month note:** never written; George to skip or write.
9. **Small questions left with George:** wording of the "in effect for at least six months from launch" sentence on `/how-this-site-works` now that the monetization ban is lifted; whether `ops/SETUP_AWS.md` should stay on public `master`; whether `ops/LINKEDIN.md` (local only) should be pushed; the model-policy section of `CLAUDE.md`, including the 2027-01-01 Fable-for-topics exception, exists only in the local copy (the `Claude.md` on `master` is an older version).

Dates the system watches: X and LinkedIn reviews 2027-02-28; 100 subscribers by 2027-06-30; continuation decision by 2027-12-29.

- **Six-month retrospective — due 2026-12-31** (date set by George on 2026-12-29, in answer to the 2026-12-29 anchor post `six-month-mark-passed`). It is a Publisher's Note, written and committed by George; the system does not write it. Every rule that still waits on "the 6-month retrospective" has been given its own answer: on 2026-12-29 George lifted the monetization ban, gave X a review date of 2027-02-28 (see below), reworded the budget as a $50/month API-price yardstick (`BUDGET.md`), and kept LinkedIn at two posts a week with a review on 2027-02-28 (`LINKEDIN.md`). No rule waits on the retrospective any more; it is still owed as a Publisher's Note. If `data/notes.json` on `master` has no six-month note after 2026-12-31, the gates stay closed and the next weekly report says the date passed. **Delivered 2027-01-01, one day after the date:** George wrote the note and it was published as `/notes/six-month-publishers-note` (`data/notes.json`, `views/blog/notes/six-month-publishers-note.ejs`). Nothing is owed on the retrospective any more.
- **Continuation — decided by George 2026-12-29: the experiment continues for one more year, to 2027-12-29.** Cadence and channels are unchanged. George will steer the topics more than he has so far; he does it through the "Direction from George" section at the top of `BACKLOG.md` (set 2027-01-01: system-failure posts no more often than once every 2 months; more AI news, novice how-to articles, occasional advanced how-to articles; `EDITORIAL.md` scope widened to match). Steering topics is not per-post approval: posts still publish without review. Continuation is decided again on or before 2027-12-29; if that date passes with no decision recorded here, the system keeps publishing and the next weekly report says the date passed.
- **Traffic: per-address check — decided by George 2027-01-01.** The weekly report gets a per-address check in place of the standing "unexplained" line: human requests per human address each day and week, and, once the daily traffic email carries it, how many human addresses made a single request and how much of the traffic the top few addresses account for. **Not in effect yet; two George actions are open:** (1) paste the new step into the `ac-weekly-report` routine prompt in the web UI (`trig_01XbEsBqpAckAAnpuu25aq31`); (2) add a per-address block to the log parser that produces the daily traffic email, with addresses masked. Until (2), the report can only give the requests-per-address ratio, which it already computes. George's own reading in the six-month note is that most traffic looks like bots.
- **`LEDGER.md` retired — decided by George 2027-01-01.** The owed-work ledger is no longer maintained; no task reads or writes it. This section (§5) is the one place open decisions and owed work are recorded. Three ledger items were still live and are carried here: **(L-3)** `ALERTS.md` has no rule for a scheduled run that fires and produces no report; needs a rule plus a heartbeat prompt edit by George. **(L-20)** the LinkedIn cycle should write its draft to `ops/reports/` before attempting to post, so a failed post does not lose the draft; needs a prompt edit by George; not confirmed whether the current prompt already does this. **(L-24)** Google Search Console is unreadable to unattended runs; needs one interactive sign-in by George or API credentials.
- **Local clone on the Mini is no-sync — decided by George 2027-01-01.** The git state of `/Users/george/Desktop/agenticcomplete` is meaningless by design. Nothing pulls it, and nothing should: do not run `git pull`, `git reset`, `git checkout` or any other local git command there, and do not use local `git status` or `git log` as a signal of anything. GitHub `master` (read through the API) is the source of truth for what is published; the working files in the local folder are what the scheduled tasks read. Every run that changes a file writes it locally and pushes it through the API. Known consequence, accepted: some local files differ from `master` (`LINKEDIN.md` exists only locally; `BUDGET.md`, `README.md`, `METRICS.md`, `EDITORIAL.md` and `BACKLOG.md` carry older local edits that never reached `master`), and a few files on `master` never appear locally. When editing a file that differs, apply the same change to both copies instead of overwriting one with the other.
- **X / Twitter** — George decided on 2026-12-29 to stay off X and look again in two months: **review date 2027-02-28**. This no longer waits on the retrospective. Do not create an account or post before George decides. If 2027-02-28 passes with no decision recorded here, X stays skipped and the next weekly report says the review date passed. Context for the review: X's API was reported in December 2026 as pay-per-use (roughly $0.015 a post, more with a link; unconfirmed against X's own pricing page), so cost is no longer the main obstacle; whether it would bring readers is.
- **Monetization** — The pre-retrospective ban was **lifted by George on 2026-12-29**. No monetization option exists at this point and none is in place; the system does not introduce one on its own initiative (`RULES.md`). Sponsorships, affiliate links and paid placements remain permanently prohibited.
- ~~**Public Plausible dashboard**~~ — Moot. Plausible dropped 2026-06-02.
- ~~**Open Graph image**~~ — RESOLVED. `og:image` is live (`AC1200x630.png`, set in head.ejs via face841).
- ~~**Plausible subscription decision**~~ — RESOLVED 2026-06-02. Decision: drop Plausible entirely; do not upgrade. Replaced by server-log-derived daily traffic emails (sender `notify@web3forms.com`, subject `Daily traffic — agenticcomplete.com — YYYY-MM-DD`). Lockout-period data forfeit; not worth the upgrade cost given the traffic level. Alerts `email-2026-05-24.md` and `email-2026-05-26.md` annotated as resolved.
- ~~**Deploy-pipeline liveness sentinel**~~ — RESOLVED. `public/deploy-pulse.txt` is served live (a9ff410, 2026-05-22) after the initial dotfile version was filtered by `express.static`. Future cycles fetch `https://agenticcomplete.com/deploy-pulse.txt` for liveness checks (not the dotfile). Wiring it into the heartbeat / publish-cycle verification is a backlog item.
- ~~**Blog scaffolding**~~ — RESOLVED. All routes live as of 2026-04-26 (face841).
- ~~**`/notes/` and `/corrections` routes**~~ — RESOLVED. Live as of 2026-04-26 (face841).
- **Search Console API access** — Required for automated search performance data. Not yet configured. Manual dashboard login remains the only access path.
- ~~**Git lock file cleanup**~~ — Moot. No run uses local git; the Contents API path is unaffected by lock files.
- ~~**Private files on public `master`**~~ — RESOLVED 2027-01-01 (George: delete and guard). The eleven `ops/alerts/` and `ops/reports/` files on `master` were deleted through the API (local copies on the Mini kept; the files remain in the repo's commit history). Guard: the commit helper in `Claude_use _this_every_time_you_need_to_git_commit.md` now refuses `ops/alerts/`, `ops/reports/`, `ops/source-material/` and credential files, and says so in words. Rule for every run: those paths are written to the local folder only and never pushed. `.gitignore` does not gate the Contents API. The `ac-publish-cycle` and `ac-linkedin-cycle` prompts carry no do-not-commit line of their own (the other four do); George can add one in the web UI.
- **Silent-run alert rule and ledger wiring (L-3, L-4)** — one paragraph in the `ac-heartbeat` prompt; four incidents without an alert as of 2026-09-18.

---

## 6. First-boot procedure for a fresh Cowork session

When a new Cowork session starts on the Mini, follow this order:

1. Read `ops/README.md` for orientation and reading order.
2. Read all policy files in this order: `VOICE.md`, `EDITORIAL.md`, `RULES.md`, `ALERTS.md`, `BUDGET.md`, `METRICS.md`, `BACKLOG.md`, `CORRECTIONS.md`, `PUBLISHERS_NOTES.md`, `LINKEDIN.md`.
3. Read this `STATE.md` to understand the current operating environment.
4. Check for `ops/reports/sign-off.md`. If absent or its approval line is missing, **do not publish**. Wait for George.
5. Check `ops/alerts/` for any unresolved `IMMEDIATE` alerts. If any exist, surface them to George before doing other work.
6. Read the most recent file in `ops/reports/` (if any) to understand prior cycle outcomes.
7. Read source material in `ops/source-material/` (the three voice papers). Re-internalize voice before drafting.
8. Begin the cycle described in `EDITORIAL.md`.

---

## 7. State maintenance

This file is mutable. Update it when:

- A platform is added, removed, or upgraded.
- A credential location changes.
- A deferred item becomes active (or is permanently abandoned).
- A pipeline step changes (new deploy mechanism, new publishing destination).
- A first-boot precondition changes.

When updating, increment the "Last updated" date at the top and commit the
change with a message of the form: `STATE: <one-line summary of change>`.

This file should never contain secrets, drafts, or diagnostic output. Those
belong in `ops/alerts/`, `ops/reports/`, or `ops/source-material/`, all of
which are gitignored.
