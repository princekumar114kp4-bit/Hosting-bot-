# Hosting-bot-

## v31: polling loop fix (bot stops replying after a ban or a repeated update)

- Root cause: the private-chat filter dropped some updates (group, banned user, repeated) before the library moved the update offset past them. Telegram sent the same unconfirmed update again at once, it was dropped again, and the polling loop spun in a tight loop. The dedup memory expired every 10 minutes, which re-armed the loop. This is why the log showed millions of "Dropped 1 re-delivered update" lines.
- Fix: the offset now moves past every update in a batch before any filtering. Dropped updates still count as a heartbeat. The dedup memory is small and bounded and only a safety net. Polling restarts keep the last update number.
- A handler or batch error never escapes into the polling thread. An update that fails 3 times is skipped for good and the offset keeps moving.
- Watchdog: at most one polling recovery per 5 minutes. After 3 recoveries that did not help, while Telegram still answers, the process exits with code 1 (same `os._exit` path as before).
- Logs: per-update drop lines are summarised once per 60 seconds. A global filter caps any repeated line at 10 per minute.
- Log group: BOT STARTED and BOT STOPPED cards are no longer sent to the log group. Ban, file upload/hosting, user join, security, unban cards are unchanged.
- Interim workaround for a deployed v30 bot: a quick restart on Railway clears the stall.
- Version shown as `v31`.
- Not run live. Checked with an offline fake-Telegram harness (`tests/loop_tests.py`: fails on v30, passes on v31), the freeze, gate and run test sets.

## v30: freeze fix (bot stops replying but the process stays up)

- Most likely cause: the Telegram side stalls while the process and the health page keep running. Handler threads or the polling thread wait on a slow Telegram call, and the rate-limit retry could wait for minutes. Updates then queue up with no error. A restart clears it. (Not confirmed from logs; the watchdog below will show the real stack next time.)
- Telegram calls that send a "you are banned" notice no longer run in the polling thread. They run in a short side thread.
- A Telegram rate-limit wait is capped at about 60 seconds per call (it used to be unbounded).
- The log queue drops the oldest card when full instead of blocking the caller.
- The `ncat` scan rule and the token-mask pattern are bounded (no quadratic scan on long lines or long digit runs).
- Polling restarts clear the stop flag first, so a restart after a stop request is not skipped.
- Watchdog thread: checks every 15 s. Every 60 s it asks Telegram for `get_me`. It counts as stuck when no update batch has come in for 180 s, or when all 20 handler threads have been busy for over 120 s. When stuck it writes all thread stacks to the bot log, sends the owner one private alert, and asks polling to restart. If it is still stuck about 120 s later and Telegram answers, the process exits with code 1 so Railway starts it again. If Telegram itself cannot be reached, it does not exit (it only notes that once).
- `/health` returns HTTP 503 with `status: stuck` while the Telegram side is stuck. The Railway pinger only logs; it does not kill anything.
- Owner-only `/threads` command (private chat): shows the status, last answer age and the thread groups.
- Checked and left as they are: no bare `except:` clauses, no unreachable code, and the start-up wrapper for the resume routine is intended (it only adds a lock).
- Version shown as `v30`.
- Not run live: checked by compile, the old scanner and gate test sets, and a standalone freeze test set (watchdog decisions and recovery on a fake clock, the log queue, the rate-limit cap, the ban notice, regex timing on 200 KB input).

## v29: private chats only

- The bot works only in private chats. Updates from groups, supergroups and channels are dropped before any handler runs: no replies, no "not allowed" notes, no ban or security action, no new-user registration and no file download can start from a group. Inline queries are ignored.
- A file uploaded in a group is never hosted. Uploads and commands work in private chats only.
- The log cards still go to the log group (`LOG_GROUP`, default `@U_BOTS_Chats`). That path is unchanged.
- If a chat type cannot be read, the update is let through (only a known group, supergroup or channel is dropped).
- A failed start now logs the real exception type and message to the bot log. The owner and admins get a short reason in their private chats. Users still see the same short card. A start that already sent its result no longer adds a second generic "failed" card.
- Private chat behaviour is otherwise unchanged. Version shown as `v29`.
- Not run live: checked by compile and by a standalone test set only.

## v28: fixes to v27 (false blocks)

- MEDIUM no longer stops a start. It only alerts the owner and admins (the bot still starts). Set `STRICT_SCAN = True` in the code to make MEDIUM block again.
- HIGH is still the only level that blocks and bans. Weak single signals (a file name with "hack", `eval` of text, a plain folder listing with sending) score nothing now. Walking the whole disk and sending files out is HIGH.
- The check never stops a start on an internal error (it logs and lets the start go on).
- Run-time watch: only real paths count (no free-text matches), and a flagged process tree is stopped before the ban.
- Hosted scripts also get `LD_LIBRARY_PATH`, `SSL_CERT_DIR`, `PIP_TRUSTED_HOST` and `PIP_CONFIG_FILE` when set.
- Not run live: checked by compile and by a static test set only.

## v27: hardened hosting (code check, run-time watch, owner tools)

- Code check: every .py, .js, .mjs, .cjs and .sh file (inside zips and GitHub deploys too) is read, never run, before it is saved and again before every start (manual start, auto-restart, scheduled restart, restore on boot, Run All).
- HIGH (for example another user's hosting folders, system secrets, whole-disk walks, remote shell, mining, root escalation, disk wipe, saved passwords or wallets): the upload is refused. For a normal user the flagged files are removed, the user is banned through the usual ban and a security alert goes to the owner and admins. Owner and admins are never banned; they get a warning only.
- MEDIUM (for example hidden or run-time-built code, download-and-run, kill-all, hacking-tool file names, folder walk plus sending data): nothing starts. The owner and admins are alerted. The owner can allow one exact file with `/allowfile <user id> <file name>`; the allow is tied to that file's content, and HIGH is never allowed.
- Run-time watch (Linux, every 6 seconds): a hosted script or one of its child processes that reaches for another user's storage, the bot's data or /etc/shadow is stopped, its owner banned and the file removed. Owner and admins are not touched.
- Hosted scripts get only a short list of harmless environment variables (no bot tokens, keys, passwords or owner settings).
- Bot data folder set to owner-only access on start where the system allows it.
- New owner commands: `/scanrules` (what is checked), `/allowfile`, `/banid <user id>` (same ban as the other tools, refuses owner and admins), `/purge <user id>` (stops the user's bots and deletes their folders and records, with path safety checks). `/bans` and `/unban` are unchanged.
- Limits: static checks can be bypassed by determined obfuscation. Real isolation needs a container or a separate system user per hosted script.

## v26: premium group log, referral lock off

- The referral lock for new users is OFF (`REFERRAL_LOCK_COUNT = 0`). Nobody has to bring referrals before hosting. Referral links and rewards still work.
- Group log cards have a new look: banner, colour dot line, event badge (NEW USER, FILE HOSTED, BOT STARTED, BOT STOPPED, SECURITY ALERT, BAN, UNBAN), a quote block with the fields, a running "Users on bot" count, the time in IST, and a footer with the version.
- Security and ban cards get the user's first name when Telegram can give it (asked once, then remembered, in the log thread only).

## v25: group log

- Events are posted as a premium card to the log group (default `@U_BOTS_Chats`).
- Set the `LOG_GROUP` environment variable to change the group (a @username or a numeric chat id). An empty value turns the log off.
- The bot must be a member of the group, as an admin, so it can post.
- Logged: new users (first time they get in), file uploads and GitHub deploys, bot start and stop from the panel, bans, and security incidents.
- Only names, ids, file names and sizes are logged. Message text, file contents and secrets are never logged.
