# Good Boy changes

## 4.1.3
<!-- members -->
Server admins can now find the verification-panel publishing controls in the dashboard's dedicated Panels tab, making it easier to put the verification panel where new members can use it.
<!-- /members -->

**Verification panel is easier to find.** The launcher now has a dedicated Panels tab for modules that can publish panels, including verification. The action is no longer hidden inside Setup.

**Welcome and goodbye connection recovery.** When Discord only accepts a reduced-intent connection, Good Boy now retries the full intent set automatically every minute. This allows member join and leave events to recover after Server Members Intent is enabled, without a manual restart. Discord action failures now include the server ID in the process log.


The product is **Good Boy**; each heading below is a version of it. "Version 3" means the older 3.x app.

## 4.1.2
<!-- members -->
Discord command registration is fixed. Good Boy now checks every slash-command and sub-command description before sending it to Discord, fills in missing descriptions, and keeps descriptions within Discord's 100-character limit.
<!-- /members -->

**Fix: slash commands register successfully.** Discord rejects a command list if even one command or sub-command has an empty or overlong description. Good Boy now supplies a safe fallback when a description is missing, trims whitespace and limits descriptions to 100 characters. A regression test checks every registered command, sub-command and nested group.

## 4.1.1
<!-- members -->
a few fixes 🛠️ /rank shows your level card again, /whatsnew and /about work again, and the old copies of commands that did nothing are gone from the command list. on your phone the dashboard uses the whole screen again
<!-- /members -->

**A new Discord banner, and Good Boy's pictures stay current by themselves.** Bots that wear the Good Boy look get the new banner with the Good Boy logo. From now on, when an update brings a new Good Boy picture, banner or app icon, a bot still wearing the Good Boy look puts the new one on by itself, a little after Good Boy opens. Bots with their own name and pictures (a licence with your own branding) are never touched.

**Bot news posts updates again.** Bot news only looks for a new version when the bot starts. If it was set up while the bot was running (turned on, or its channel picked), the next start had no version on record, so it noted the new version quietly and posted nothing. That is why 4.1.0 did not show up in admin channels. Now, when a bot news channel is set and no version is on record, the version that is starting is posted. Picking a bot news channel on the dashboard is also enough to get news, unless the module was switched off on purpose.

**Send each kind of log to its own channel.** `/logs send` picks a channel for one kind of log: warnings, timeouts, kicks, bans, AutoMod, deleted messages, edited messages, purges, staff alerts, lockdowns, raid and anti-nuke alerts, economy resets, joins and leaves, role changes, nickname changes and voice. A log with no channel of its own goes to the mod log (or the server log for joins, roles, nicknames and voice), as before. `/logs setup` shows where each one goes, and the dashboard has them under Moderation → **Where each log goes**.

**Less noise in the message log.** Messages Good Boy removes itself are no longer logged as deleted: sticky messages being moved down, wrong numbers in counting, short notices and purges (a purge has its own log card). Messages other bots delete are left out too. When someone deletes one of Good Boy's own messages, such as an announcement or something sent with `/say`, it is still logged, now with what it said.

**An exact copy of every warning.** The log card for a warning, timeout, kick or ban now shows word for word what the member was sent by DM, or says it was not sent when DMs to members are off. The copy is also kept with the case, so the app's Cases page shows it, finds it in a search and includes it in the spreadsheet export.

**The phone and web dashboard use the whole screen again.** On a phone, opening a section of the menu made it stand up as a column inside the bottom bar, which pushed every page into the top half of the screen. The menu now stays one row along the bottom and pages use the full height. The computer layout is unchanged.

**`/migrate` is back: move from other bots without setting everything up again.** `/migrate scan` (admins) reads what Carl-bot, MEE6, Dyno, YAGPDB, Statbot, TTS Bot, Lawliet, Tatsu or ProBot left in the server (up to 1,000 messages per channel) and lists what it can bring over: reaction-role messages (Good Boy answers the same reactions), button and dropdown role menus (replaced by a Good Boy menu in the same place), log channels, the starboard, welcome and goodbye messages, roles given on join, counter channels, custom commands members used, the ban list (copied into the moderation history) and MEE6 levels from its public leaderboard (nobody goes down). It also shows which commands members used and what to use in Good Boy instead. Nothing changes until you pick what to bring over or press **Bring everything**.

