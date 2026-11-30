<div align="center">

<img src="src/dashboard/public/good-boy-logo.png" alt="Good Boy logo" width="120">

# Good Boy

**One Discord bot. A complete toolkit for your community.**

Good Boy brings moderation, automation, tickets, roles, levels, games, music, community tools and more together in one configurable Discord bot. Choose the modules your server needs and manage them through an integrated dashboard.

[![Download Good Boy](https://img.shields.io/badge/Download-Good_Boy-5865F2?style=for-the-badge&logo=windows&logoColor=white)](https://basicghostlabs.com/goodboy/download)
[![Basic Ghost Labs](https://img.shields.io/badge/Visit-Basic_Ghost_Labs-222222?style=for-the-badge)](https://basicghostlabs.com)

**Recommended:** Download Good Boy from the official Basic Ghost Labs website. The website is the main destination for downloads, product information, updates, pricing and customer support.

[Website](https://basicghostlabs.com) · [Download](https://basicghostlabs.com/goodboy/download) · [Features](#features) · [Getting-started](#getting-started) · [Support](https://basicghostlabs.com/contact#ticket)

</div>

---

## Meet Good Boy

Running a Discord community often means installing and managing several separate bots. Good Boy brings many of those everyday tools into one place, with server-by-server configuration and a dashboard designed to make administration easier.

- **One bot, many tools.** Moderation, AutoMod, verification, tickets, levels, roles, games, music, feeds and more.
- **Configurable for each server.** Enable the modules you want and configure them independently for every server.
- **A dashboard built in.** Manage settings, moderation, support tools and community activity from a browser, including on your phone.
- **Made for communities.** Give staff useful tools while keeping permissions and access under server control.
- **Your bot, your environment.** Run Good Boy on your own Windows computer or host it on a machine that stays online.

Good Boy's core features are free to use. Optional Supporter plans and hosting services are available through the official website for customers who want additional perks or managed hosting. See the [official website](https://basicghostlabs.com) for current plans and details.

## Features

| Category | What you can do |
|---|---|
| **Moderation and AutoMod** | Warn, timeout, kick and ban members; review case history; configure spam, scam-link, invite, mention and other message filters; use raid protection and moderation logs. |
| **Verification and members** | Set up verification panels, optional picture captcha, welcome and goodbye messages, member profiles, birthdays and automatic roles. |
| **Tickets and modmail** | Create support panels, custom ticket types and forms; assign staff, set priorities, keep staff notes, create transcripts and manage member DMs through modmail. |
| **Roles and permissions** | Build self-service role menus, reaction roles, timed roles, automatic roles and game roles. Control dashboard access for staff. |
| **Levels and community** | Award text, voice and reaction XP; create level rewards; view ranks, leaderboards, server activity and weekly recaps. |
| **Economy and games** | Add virtual currency, daily rewards, shops, pets, fishing, arcade games, trivia, blackjack, slots and other community activities. |
| **Critters and social tools** | Collect, trade and battle critters; use family trees, marriage features, roleplay actions, counting and word-chain activities. |
| **Engagement** | Run giveaways, polls, suggestions, starboard posts, scheduled announcements and conversation prompts. |
| **Music and voice** | Use a shared music player, queues, radio and supported media links; enable text-to-speech and join-to-create voice rooms. |
| **Feeds and integrations** | Receive updates from services including YouTube, Twitch, Kick, Reddit, RSS, GitHub and other supported feeds. |
| **Statistics and utilities** | Track server and member activity, invites, achievements, reminders, custom commands, sticky messages, highlights and more. |
| **Backups** | Create and schedule snapshots of supported server configuration, then restore missing items when needed. |

Good Boy also supports custom artwork for supported roleplay and critter features. See the [custom art guide](docs/CUSTOM-ART.md).

### Replace multiple bots

Good Boy includes a migration scanner that can identify selected settings and features left behind by bots such as Carl-bot, YAGPDB, Statbot and TTS Bot. It can help you review and recreate supported configurations.

See the [migration guide](docs/REPLACING-OTHER-BOTS.md) for details.

## Getting started

### 1. Download from the official website

Visit the [Good Boy download page](https://basicghostlabs.com/goodboy/download) and download the Windows installer.

### 2. Install and set up your bot

Open the installer and follow the setup steps. The app guides you through creating a Discord application, adding your bot token and inviting the bot to your server.

### 3. Configure your server

Once Good Boy is running, use `/modules` in Discord to choose which features to enable. Each server has its own settings, so you can configure the bot differently across communities.

### 4. Open the dashboard

Use the dashboard included with the Windows app to manage your bot. You can also configure a secure dashboard link to access it from another device.

For help with setup, visit the [Basic Ghost Labs website](https://basicghostlabs.com) or contact [customer support](https://basicghostlabs.com/contact#ticket).

## Hosting Good Boy

Good Boy runs while the computer or server hosting it is online.

- **Windows:** Use the Good Boy desktop app to install, start and manage your bot.
- **Self-hosted server:** Good Boy can also run on supported Linux systems, including Ubuntu, Debian and Raspberry Pi OS.
- **Managed hosting:** Basic Ghost Labs offers hosting plans for customers who would rather have their bot hosted for them. See the official website for current availability and pricing.

For advanced self-hosting instructions, see [Always Online](docs/ALWAYS-ONLINE.md) and [Hosting](docs/HOSTING.md).

## Things to know

A few practical details help Good Boy work as expected:

- **Discord permissions matter.** Give the bot the permissions required for the features you enable. Its role must be placed above the roles it needs to manage.
- **Some Discord features need privileged intents.** Enable the required intents in the Discord Developer Portal when setting up your application.
- **Your bot needs an online host.** If you run it on your personal computer, it will go offline when that computer shuts down or loses its internet connection.
- **External media has separate requirements.** Some music and media-link providers require the bot owner to enable the relevant option. Availability can also depend on the provider.
- **Large bot deployments may need Discord verification.** Discord applies verification and privileged-intent requirements to bots operating at larger scale, including bots in 100 or more servers.
- **Keep your bot token private.** Anyone with the token can control your bot. Never post it in a public channel, screenshot or repository.
- **Only install trusted modules.** Modules run as part of the bot. Use modules from sources you trust.

Good Boy is a Discord application and is subject to Discord's platform rules, permissions, API availability and rate limits.

## Privacy and data

Good Boy is designed to keep its operating data with the environment where you run it. Server data is stored locally with the bot rather than in a shared central Good Boy database.

Some features necessarily retain information to work—for example, ticket transcripts, suggestions, announcements and optional moderation logs. Configure these features according to your community's needs and publish the appropriate privacy information for your server.

Protect your bot token and the computer or server where Good Boy stores its data. For company and product information, visit [Basic Ghost Labs](https://basicghostlabs.com).

## Help and customer support

For product information, downloads, account services, updates and customer support, use the official Basic Ghost Labs website:

- **Website:** https://basicghostlabs.com
- **Good Boy download:** https://basicghostlabs.com/goodboy/download
- **Customer support:** https://basicghostlabs.com/contact#ticket

The website is the recommended place for customers to get Good Boy and receive product assistance.

## Advanced installation and development

The official website is the recommended download route for regular customers. GitHub is maintained as an alternative source for people who specifically prefer to install or build Good Boy themselves.

- [Alternative Windows installers and releases](https://github.com/jamiechastain10-blip/Good-Boy-Bot/releases)
- [Source code](https://github.com/jamiechastain10-blip/Good-Boy-Bot)
- [Module development guide](docs/MODULES.md)
- [Architecture notes](docs/ARCHITECTURE.md)
- [Changelog](CHANGELOG.md)

The repository includes the original Node.js code and the current Rust application under `v4/`. Advanced source builds require the relevant development tools and dependencies; they are not necessary when installing through the official website.

---

<div align="center">

**Good Boy**  
A Basic Ghost Labs product

© 2026 Basic Ghost Labs. All rights reserved.

[Official Website](https://basicghostlabs.com)

</div>
