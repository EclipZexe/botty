# Botty

An all-in-one Discord bot for community security and server setup — tiered join verification, moderation, themed server templates, and a web dashboard.

This repository is documentation only. It describes what Botty does and how it is built; the implementation lives in a separate private repository.

---

## What it does

### Verification that resists raids without punishing real users

Most verification bots pick one extreme: a single button that any self-bot defeats, or a captcha that every legitimate member has to solve. Botty scores each join instead.

When someone clicks **Verify**, the bot weighs account age, whether an avatar is set, how many joins have arrived in the last few minutes, how closely the username resembles other recent joiners, and whether the server is currently under attack.

- **Normal join** → verified instantly, one click, no friction.
- **Suspicious join** → the same button escalates to an image captcha delivered by direct message.
- **DMs closed** → falls back to a private in-channel challenge. This matters more than it sounds: a large share of Discord users have DMs disabled, and a verification flow that only works over DM strands them with no way forward.
- **Raid detected** → when joins spike past a configured threshold, every join gets the captcha automatically, moderators are alerted, and the server can lock down until it passes.

### Moderation and anti-raid

Warnings, timeouts, kicks and bans, each recorded as a numbered case with history you can pull up per member. Anti-nuke limits protect against mass channel or role deletion, including from a compromised administrator account.

Content filtering is configured through **Discord's own AutoMod** rather than reimplemented in the bot. That is a deliberate design choice: it needs no privileged message-content access, and Discord blocks matching messages before they are ever posted instead of the bot racing to delete them afterwards.

### Logging

Message edits and deletions, joins and leaves, moderator actions, and role, channel and permission changes — each routed to a channel you choose.

### Server templates

Discord's built-in server templates carry channels, roles and permissions, but deliberately exclude emojis, messages and artwork. Botty's templates fill that gap.

Each theme defines the channel and category structure, a role hierarchy with colours and permissions, a matching emoji set, and pre-built welcome, rules and information embeds with banner art.

Eight themes ship with the bot: **Gaming, Anime, Community, Aesthetic, Study, Creative, Esports, Minimal.**

Applying a template shows a full preview first and nothing is written until you confirm. Execution runs in dependency order and keeps a rollback journal, so a failure partway through undoes itself rather than leaving a half-built server. Applying to a server that already has content is additive by default — anything destructive requires typing the server name to confirm.

You can also export any server you own back into a reusable template.

### Assets

Emojis and banner artwork come from free-to-use sources, and every downloaded asset records where it came from and under what licence, so anything can be audited or removed later. Adult-content categories are filtered out unconditionally.

Artwork for the built-in templates is generated ahead of time and ships with the bot, so applying a template costs nothing at runtime and works even with no network access.

### Dashboard

Every setting lives in a web dashboard rather than behind configuration commands. Sign in with Discord, pick a server you manage, and configure verification, moderation, logging, onboarding, tickets and templates from one place.

This is why the command list stays short — **ten commands total**, covering only the things you actually do in chat. Configuration belongs in a UI, not in a forty-command autocomplete list.

### Onboarding and engagement

Welcome and farewell messages, automatic roles on verification, self-assignable role menus, levelling with rank cards, and a ticket system with transcripts.

---

## How it is built

| Layer | Choice |
| --- | --- |
| Language | TypeScript, end to end |
| Bot | discord.js, shard-ready |
| Web | Next.js with Discord OAuth |
| Data | PostgreSQL via Prisma |
| Cache & messaging | Redis |
| Deployment | Docker Compose |

The bot and the dashboard share one schema and one set of validated types. The dashboard writes settings, the bot picks them up immediately over Redis, and neither exposes an API to the other — which keeps the bot's only external surface the Discord gateway itself.

Everything runs from a single Docker Compose file, identically on a laptop or a server, so the hosting decision stays reversible.

---

## Security

- Secrets come only from the environment and are validated at startup — a missing or malformed value stops the process immediately rather than failing obscurely later.
- Captcha answers are stored hashed, and each challenge token is single-use with a short expiry.
- Databases and caches are never exposed to the public internet.
- Asset downloads are guarded against requests to internal network addresses.
- Dashboard permissions are re-checked against Discord on every change, never trusted from the browser or a stale session.
- Every configuration change is recorded with who made it and what it was before.

---

## Status

**In active development.** The foundation is complete and verification is next.

| Phase | Scope | State |
| --- | --- | --- |
| 0 | Project foundation, database, command framework | Complete |
| 1 | Verification and raid detection | In progress |
| 2 | Moderation, AutoMod, anti-nuke, logging | Planned |
| 3 | Asset pipeline and server templates | Planned |
| 4 | Onboarding, roles, levelling, tickets | Planned |
| 5 | Web dashboard | Planned |
| 6 | Deployment and hardening | Planned |

Not yet accepting public invites.

---

## Design notes

A few decisions worth explaining, because they run against common practice.

**Configuration does not belong in slash commands.** Bots that expose every setting as a command end up with sprawling menus nobody can navigate. Botty keeps ten commands for in-the-moment actions and puts the rest in a dashboard.

**Removing the bot does not erase your settings.** A server that removes Botty and adds it back keeps its configuration. Treating removal as deletion is hostile and unrecoverable.

**Every module starts switched off.** A server that adds Botty for verification alone should not suddenly receive levelling notifications and welcome banners it never asked for.

**Asset licensing is tracked, not assumed.** Pulling images from arbitrary search results and redistributing them is a real problem that most bots ignore. Botty prefers sources intended for reuse and records provenance for everything it stores.
