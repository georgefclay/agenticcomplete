# ALERT-OPERATIONAL: LinkedIn post failed (2026-12-08 ~16:10 UTC)

**Step failed:** 8a (select_browser). Nothing was posted.
**What happened:** Gating passed (sign-off present; no live IMMEDIATE alerts). Draft written and self-checked (all 9 items pass) and saved to `ops/reports/linkedin-post-2026-12-08-16.md` (STATUS: DRAFTED, NOT POSTED). `select_browser` with the Mini's pinned deviceId `466fb206-26ee-4816-83a1-02b519394777` returned: `No connected browser has deviceId "466fb206-..."`. Retried once after 30 s; same error. Per the task prompt, list_connected_browsers was not called and no other browser was used. No LinkedIn page was opened.
**Likely cause:** Chrome on the Mini is closed, the Claude extension is signed out/disconnected, or the Mini is asleep/offline (the device bridge to the Mini's folder still worked during this run, so the machine itself was reachable). A changed deviceId (extension reinstall) is also possible.
**Not consecutive:** previous LinkedIn slots 2026-11-03 through 2026-12-04 all posted, so this is 1 failure, not an escalation under "Repeated task failures."
**What George needs to do:** on the Mini, open Chrome, confirm the Claude extension is connected and signed in, and that LinkedIn is signed in as `georgefclay`. If the extension was reinstalled and the deviceId changed, update STATE.md §4b and the task prompt. The drafted post can be published by the next run or manually from the record file.

**RESOLVED 2026-12-08 (evening):** the Mini's extension reconnected under the same deviceId; the drafted post was published on George's instruction. Record: `ops/reports/linkedin-post-2026-12-08-16.md`.
