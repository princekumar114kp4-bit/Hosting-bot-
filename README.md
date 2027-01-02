# Hosting-bot-

## v35: /start is one video card (current)
What changed from v34:
- The multi-step text animation for /start is removed. Each /start now does three things, in order:
  1. A small reaction (ghost, falls back to ⚡ and 🔥) on the user's /start. It is removed after about 3.2 seconds.
  2. A small flash, "✨ 🦋 ✨ / Ready!", sent and deleted after about 0.3 seconds.
  3. ONE video message. Its caption is the dashboard card and its buttons are attached. An optional butterfly reaction is put on the card.
- The card shows the title (BOT_TITLE), "Next-Gen Hosting Studio", the status with the current theme (Cyber Neon by default), the masked account number, the KEY FEATURES list (only things the bot really does) and a closing line. The caption stays under Telegram's 1024-character limit. For long names the title is shortened, and the card drops features if needed.
- Card fallbacks: full card, then compact card, then minimal card. If no video can be sent at all, the same card goes out as a normal text message with the same buttons.
- Welcome video sources, in order:
  1. A file_id saved in the database with `/setwelcome`.
  2. `welcome_video.mp4` beside bot.py. It is uploaded once and its file_id is saved for next time.
  3. `BANNER_VIDEO` environment variable (a video link), if set.
  4. None: the text card.
  A saved file_id that Telegram refuses falls back silently to the next source, with one log line.
- New owner/admin commands (private chat only, owner and admins only):
  - `/setwelcome`: reply to a video (or send a video with the caption `/setwelcome`) to save it. Videos sent as animations or as video files also work. A short confirmation follows, then a /start preview.
  - `/welcomevideo`: shows which welcome video is saved.
  - `/delwelcome`: clears the saved welcome video.
  These are listed under "Admin Features" in the admin help.
- The effect (`START_EFFECT_ID`) is tried first. If Telegram refuses it, the message is sent again without the effect, and the log says "effect rejected".
- Every step runs off the handler thread with a hard time limit. The /start handler returns at once. One run per person at a time, so rapid /start presses do not stack.
- Each /start writes ONE INFO log line, for example `start: reaction ok, flash ok, video saved failed: ..., card text ok, card ok, butterfly reaction ok`. Tokens are never written to the log.
- The dashboard buttons all go to real handlers. None of them shows the old-button note.
- Unchanged from v34: security scanner, bans, run-time watch, private-chat-only gate, owner DM alerts, no group posts, no token in the code (BOT_TOKEN from the environment only). Theme screens and Cyber Neon stay.
- `/health` now reports `v35`.

Environment variables:
- `BOT_TOKEN` (required, from the environment only).
- `START_EFFECT_ID`, `BUTTERFLY_EMOJI_ID`, `GHOST_EMOJI_ID`, `WELCOME_VIDEO_FILE` as before.
- `BANNER_VIDEO` (new, optional): a video link used when no welcome video is saved or found.

Not yet verified live on Telegram (offline tests only):
- The reaction, the flash, the video message and the effect depend on Telegram accepting them. The tests use a fake Telegram side.
- Whether an old reply keyboard from a previous version stays on the screen after /start on the user's app is not verified. The flash is sent without a keyboard so it does not replace one.
- Telegram file_ids are tied to the bot that uploaded them. A saved id from another bot will be refused and the fallback is used.

Offline tests: `tests/v35_tests.py` (caption limits, video-first path, fallbacks, /setwelcome permissions, button routing, handler timing). The other test files (`v34_tests.py`, `v33_tests.py`, `run_tests.py`, `regress_run_tests.py`, `gate_tests.py`, `freeze_tests.py`, `loop_tests.py`, `no_group_tests.py`, `panel_tests.py`) still run and pass.

## v34: theme buttons fixed, Cyber Neon default, visible /start animation (history)
What changed from v33:
- Theme buttons work. In v33, every inline button went to the "old button" note, so tapping a theme (or Back, or Open Home on the NEED HELP card) did nothing. The live inline buttons (`v33_` data and `back_to_main`) now go to the normal handler. If one of them fails, the user gets a short "try again" answer, never the old-button note. Genuinely old buttons still get the old-button note and the menu.
- Cyber Neon is the default. New users and the global default both start on Cyber Neon. Auto Rotate is off by default and runs only when the owner picks Global Auto Rotate or a user picks Auto Rotate. The theme screens show "Current: Cyber Neon" with a check mark on the chosen theme. Theme choices are still saved in the database.
- The /start animation is back and is staged: a first frame ("Awakening...", "Starting Hosting Engine...", "Loading Dashboard..."), then the dashboard card builds in three steps, then the full dashboard with its buttons replaces it. The intro card is removed after the dashboard is sent. Each Telegram call has a short time limit, so a slow call cannot hold the bot. One animation runs per person at a time, so rapid /start presses do not stack.
- Draft preview, the start reaction, the flash message and the welcome video are optional. Each one is skipped quietly if Telegram refuses it. The draft preview switches itself off after the first refusal.
- Each /start run writes one INFO log line saying which steps worked and which did not, with the reason (for example `start animation: frames ok, reaction rejected: ...`). Tokens are never written to the log.
- The whole animation runs in its own thread. The /start handler returns at once.
- Unchanged from v33: security scanner, bans, run-time watch, private-chat-only gate, owner DM alerts, no group posts, no token in the code (BOT_TOKEN from the environment only). Freeze protections and timeouts are kept.
- `/health` now reports `v34`.

Not yet verified live on Telegram (offline tests only):
- The staged animation, the draft preview, the reaction and the flash depend on Telegram accepting them. The tests use a fake Telegram side.
- Custom emoji and the /start effect depend on Telegram.
- Railway: no new environment variables are needed. `START_EFFECT_ID`, `BUTTERFLY_EMOJI_ID`, `GHOST_EMOJI_ID`, `WELCOME_VIDEO_FILE` work as before.

Offline tests: `tests/v34_tests.py` (theme buttons reach their handlers, Cyber Neon default, animation steps and timings, logs, guard, timeouts, handler not blocked), plus `v33_tests.py` (updated for v34), `run_tests.py`, `regress_run_tests.py`, `gate_tests.py`, `freeze_tests.py`, `loop_tests.py`, `no_group_tests.py` and `panel_tests.py`.

## v33: premium look (history)
What's new (look and feel only, security and features unchanged from v32):
- Framed cards with a fixed 18-character divider, small-caps text, progress bars and step indicators. Card text is HTML-escaped, so a hostile user name cannot break a message.
- Six colour themes (Cyber Neon, Obsidian Lux, Royal Gold, Matrix Dark, Crimson Lux, Aurora Glass). Auto Rotate changes the theme every 5 minutes. A user can pick a theme with the new 🎨 Theme button on the main menu, and the owner sets the default with 🎨 Global Theme in Admin Settings. A user's own choice beats the owner default.
- Coloured buttons follow the active theme. If Telegram refuses coloured or custom-emoji buttons, the bot sends the same message with plain buttons (and Unicode emoji in the label), and stops trying the refused kind until restart.
- `/start` plays a short animation and then shows the dashboard. It runs in its own thread, so the handler returns at once.
- Stray text gets a small NEED HELP card with Live Chat Owner and Open Home buttons. The welcome is no longer replayed.
- `/` on the web service shows a dark status page with live stats. `/health` still returns JSON and now reports `v33`.
- BOT_TOKEN is no longer written in the code. The bot exits at start with a clear message if it is missing.
- Bot still sends nothing to groups. No store, deposit, invoice or wallet features were added.

Railway environment variables:
- `BOT_TOKEN` (REQUIRED now). Create a new token in BotFather first, because the old token was in a public repository and must be treated as leaked.
- `OWNER_ID`, `OWNER_USERNAME`, `OWNER_NAME`, `OWNER_LINK` (owner contact and button link)
- `BOT_TITLE` (default `DEMON HOSTING`), `BOT_USERNAME`, `POWERED_BY` (default `Demon Hosting`)
- `OFFICIAL_CHANNEL_URL` (Updates button link)
- `BUTTERFLY_EMOJI_ID`, `GHOST_EMOJI_ID`, `START_EFFECT_ID` (optional custom emoji and /start effect ids; leave empty to use Unicode emoji)
- `WELCOME_VIDEO_FILE` (optional, default `welcome_video.mp4`; the video is sent only if this file sits next to bot.py)
- `PORT` (web status page, set by Railway)

Not yet verified live on Telegram (offline tests only):
- Custom emoji and coloured buttons depend on Telegram accepting them. The fallback path is tested offline.
- The /start effect and the reaction on the start message depend on Telegram.
- The status page has been checked with a test client, not on the live Railway URL.

Not included in v33 (left out on purpose or not yet done): the store and wallet features, deposit, UPI QR, invoices, PNG card images, the log box, the settings language picker, a full two-column menu redesign, the four-page admin panel redesign, the /setemoji /seteffect /getid commands, and live streaming of the dashboard text.

Offline tests: `tests/run_tests.py`, `regress_run_tests.py`, `gate_tests.py`, `freeze_tests.py`, `loop_tests.py`, `no_group_tests.py`, `panel_tests.py` and `v33_tests.py` (card escaping, button fallback tiers, callback routes and size, theme rotation, /start timing, no group sends, status page, missing-token exit).

## v32: no group logs, freeze fixes
- The bot posts nothing to any group. The group log queue, all log cards and the `LOG_GROUP` setting are removed.
- Ban and security events still reach the owner (and admins, for security) as a private message, and are still recorded in the local log and database.
- Start and Restart no longer hold a bot thread while the script starts. The wait and the panel refresh run in a thread of their own. Many presses at once used up all bot threads, and the bot then stopped replying until a restart.
- Bot threads raised from 20 to 32. The import confirm button no longer makes a network call while holding a lock.
- Security is unchanged from v31: code check (HIGH blocks and bans, MEDIUM only warns), run-time watch, child environment allow-list, ban system, owner commands, referral lock off, private chats only.
- Version shown as `v32`.
- Offline tests only, not yet run live on Railway: `tests/run_tests.py` (15/15 normal allowed, 6/6 malicious blocked), `gate_tests.py`, `freeze_tests.py`, `loop_tests.py`, `no_group_tests.py` (no send to a group), `panel_tests.py`.
- The bot token must not stay in the code. Rotate it in BotFather and set it as `BOT_TOKEN` in Railway.

## v31: polling loop fix (bot stops replying after a ban or a repeated update)

- Root cause: the private-chat filter dropped some updates (group, banned user, repeated) before the library moved the update offset past them. Telegram sent the same unconfirmed update again at once, it was dropped again, and the polling loop spun in a tight loop. The dedup memory expired every 10 minutes, which re-armed the loop. This is why the log showed millions of "Dropped 1 re-delivered update" lines.
- Fix: the offset now moves past every update in a batch before any filtering. Dropped updates still count as a heartbeat. The dedup memory is small and bounded and only a safety net. Polling restarts keep the last update number.
- A handler or batch error never escapes into the polling thread. An update that fails 3 times is skipped for good and the offset keeps moving.
- Watchdog: at most one polling recovery per 5 minutes. After 3 recoveries that did not help, while Telegram still answers, the process exits with code 1 (same `os._exit` path as before).
- Logs: per-update drop lines are summarised once per 60 seconds. A global filter caps any repeated line at 10 per minute.
- Log group: BOT STARTED and BOT STOPPED cards are no longer sent to the log group. (The whole log group was removed in v32.)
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
- The log cards still go to the log group (`LOG_GROUP`, default `@U_BOTS_Chats`). (Removed in v32.)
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

## v26: premium group log (removed in v32), referral lock off

- The referral lock for new users is OFF (`REFERRAL_LOCK_COUNT = 0`). Nobody has to bring referrals before hosting. Referral links and rewards still work.
- Group log cards have a new look: banner, colour dot line, event badge (NEW USER, FILE HOSTED, BOT STARTED, BOT STOPPED, SECURITY ALERT, BAN, UNBAN), a quote block with the fields, a running "Users on bot" count, the time in IST, and a footer with the version.
- Security and ban cards get the user's first name when Telegram can give it (asked once, then remembered, in the log thread only).

## v25: group log (removed in v32)

- Events are posted as a premium card to the log group (default `@U_BOTS_Chats`).
- Set the `LOG_GROUP` environment variable to change the group (a @username or a numeric chat id). An empty value turns the log off.
- The bot must be a member of the group, as an admin, so it can post.
- Logged: new users (first time they get in), file uploads and GitHub deploys, bot start and stop from the panel, bans, and security incidents.
- Only names, ids, file names and sizes are logged. Message text, file contents and secrets are never logged.
