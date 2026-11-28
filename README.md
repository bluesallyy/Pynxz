# Pynxz

Nexus: global Discord moderation bot + web dashboard
A multi-server Discord bot (discord.js v14, TypeScript) with 85 slash/prefix commands and a Next.js dashboard for Vercel. The bot and the dashboard share one PostgreSQL database through Prisma.
```
nexus/
├── packages/core/            Shared: Prisma schema + client, command catalog, duration parser, crypto
│   ├── prisma/schema.prisma
│   └── src/{index,catalog,duration,security}.ts, scripts/create-owner.ts
├── apps/bot/                 Discord bot (runs on Railway / Render / Fly.io / VPS)
│   └── src/
│       ├── shard.ts          ShardingManager entry (production)
│       ├── index.ts          Shard process: client, intents, startup
│       ├── events.ts         Gateway events (messages, members, guild join/leave, logs)
│       ├── schedulers.ts     Timed punishments, reminders, giveaways, dashboard jobs, announcements, heartbeat
│       ├── framework/        One command definition → slash + prefix (args, context, permissions, dispatcher)
│       ├── services/         Settings cache, moderation cases, giveaways, custom commands, AFK, highlights
│       └── commands/         All 85 commands, grouped by category
└── apps/dashboard/           Next.js 15 App Router + Tailwind (Vercel)
    └── src/
        ├── lib/              Sessions, OAuth2, Discord REST, permission checks, rate limit, API wrapper
        ├── app/api/          Route handlers (auth, guild settings, owner panel)
        ├── app/dashboard/    Server dashboards
        └── app/owner/        Private owner panel
```
Architecture
```
 Discord Gateway ◄──── WebSocket ────► Bot (1 process per shard, Railway/Fly/VPS)
                                         │  reads/writes
                                         ▼
                                    PostgreSQL  ◄──── Prisma ────  Dashboard (Vercel, serverless)
                                         ▲                              │
                                         └──── BotJob queue ◄───────────┘
                                                (giveaway post/end/reroll, leave guild, sync slash commands)
 Dashboard ──► Discord REST (bot token, server-side only): roles, channels, live permission checks
```
Per-server isolation: every server-scoped row is keyed by the Discord guild ID and cascades when that guild is deleted. The bot caches settings for 15 seconds, so changes made on the dashboard reach the bot within that window.
Joining a server: `guildCreate` upserts the guild with safe defaults: prefix `?`, English, all modules on, DMs on punishment. If the bot left and is re-invited, the old settings are kept and the guild is reactivated. Guilds that join while the bot is offline are created at startup.
Leaving a server: `guildDelete` marks the guild inactive and cancels its giveaways and timed actions. Data is kept, and the owner panel can purge it permanently.
Sharding: `shard.ts` uses discord.js `ShardingManager` with `totalShards: 'auto'`. Every scheduler only processes rows for guilds held by its own shard. Each job is claimed atomically (`updateMany … where status = PENDING`), so nothing runs twice.
Dashboard → bot: the dashboard never holds a Gateway connection. Actions that need one are written to `BotJob`, and the shard that owns the guild picks them up within about 5 seconds.
Database schema (summary)
Area	Models
Servers	`Guild` (prefix, language, disabled modules/commands, channels, mute role, points & giveaway settings, case counter)
Access	`ModEntry` (mod roles/users), `IgnoredEntity` (channels/roles/users)
Moderation	`ModCase` (per-guild numbered cases), `Warning`, `Note`, `TimedAction` (unban/unmute/remove role/unlock), `RolePersist`
Community	`CustomCommand`, `JoinableRank`, `MemberPoints`, `Giveaway`, `GiveawayEntry`, `AfkStatus`, `Highlight`, `Reminder`, `StarredMessage`
Dashboard	`DashboardUser` (encrypted OAuth tokens), `OwnerAccount` (scrypt hash), `Session` (hashed tokens), `RateLimitBucket`, `AuditLog`
Plumbing	`BotJob`, `ShardStatus`, `GlobalConfig` (maintenance), `GlobalAnnouncement`, `AnnouncementDelivery`, `CommandStat`, `ErrorLog`
Commands
Each command is defined once and works both as a slash command and with the server prefix. Mentioning the bot also works as a prefix. Arguments are parsed from the same definition in both modes: users by mention, ID or name; roles and channels by mention, ID or name; durations like `10m`, `1h30m`, `7d`.
Permission levels:
Manager: server owner, Administrator, or Manage Server.
Moderator: manager, or a role/user added with `addmod`.
Everyone.
Moderators bypass ignores. Every action also checks role hierarchy for both the invoker and the bot.
Manager (25): addemote, addmod, addrole, announce, clearwarn, command, customs, delmod, delrole, giveaway, ignorechannel, ignorerole, ignoreuser, language, listmods, mentionable, module, modules, nick, prefix, purge, role, rolecolor, rolename, setnick.
Moderator (30): ban, case, clean, clearnotes, delnote, delwarn, diagnose, duration, editnote, ignored, kick, lock, lockdown, members, moderations, modlogs, modstats, mute, note, notes, reason, rolepersist, softban, star, temprole, unban, unlock, unmute, warn, warnings.
Misc (13): afk, avatar, color, dynoavatar, emotes, highlights, inviteinfo, membercount, randomcolor, remindme, roll, serverinfo, whois.
Points (1): points (view, leaderboard, add/remove/set for managers).
Fun (10): cat, dadjoke, dog, flip, itunes, pokemon, poll, pug, rps, space.
Roles (6): addrank, delrank, rank, ranks, roleinfo, roles.
At startup the bot checks that every command in `packages/core/src/catalog.ts` has an implementation, and the other way round. A missing or extra command stops the process.
Notes on behaviour:
Mutes use a `Muted` role. It is created automatically and denied Send/Speak/React in every channel, including channels created later. Mutes persist if the member leaves and rejoins.
Timed punishments (ban, mute, temprole, lock) are stored in `TimedAction` and reversed by the scheduler, even across restarts. `duration <case> <time>` reschedules one.
Giveaways have a 🎉 button. Clicking again leaves. Entries are stored in the database, and winners must still be members (and hold the required role, if one is set). Fair random selection uses `crypto.randomInt`. Rerolls exclude previous winners.
Custom commands are also registered as guild slash commands. Responses never ping @everyone or roles. Supported variables: `{user} {user.name} {user.id} {server} {channel} {membercount} {args} {arg1}..{arg9}`.
Languages: `en` and `pt` cover system messages: permission and validation errors, moderation confirmations, AFK, giveaways and settings. Data-heavy embeds (whois, serverinfo…) are in English.
Setup
1. Discord application
Create an application at https://discord.com/developers/applications. Under Bot, reset the token (`DISCORD_TOKEN`).
Under Bot → Privileged Gateway Intents, enable Server Members and Message Content. Prefix commands, custom commands, AFK, highlights, message logs and role persistence need them. Once the bot is in more than 100 servers, Discord requires verification and approval of these intents.
Under OAuth2, copy the Client ID and Client Secret. Add the redirect `https://YOUR-DASHBOARD/api/auth/discord/callback`, plus `http://localhost:3000/api/auth/discord/callback` for development.
2. Database
Create a PostgreSQL database (Neon, Supabase, Railway Postgres…). Put the pooled URL in `DATABASE_URL` and the direct URL in `DIRECT_DATABASE_URL`.
3. Install and initialise (Node ≥ 20.11)
```bash
cp .env.example .env               # fill in all values
npm install                        # also runs `prisma generate`
npm run db:migrate -- --name init  # creates packages/core/prisma/migrations and applies them
npm run build                      # core → bot → dashboard
npm run owner:create -- admin      # prompts for a password (≥12 chars) for the owner panel
npm run deploy-commands            # registers the 85 global slash commands (can take up to 1h)
#   npm run deploy-commands -- <guildId>   → instant registration in one test server
```
Commit the generated `packages/core/prisma/migrations` folder. Production deploys run `prisma migrate deploy` against it.
4. Run locally
```bash
npm run dev:bot        # single process with tsx watch
npm run dev:dashboard  # http://localhost:3000
```
Deployment
Dashboard → Vercel
Import the repository. Set Root Directory to `apps/dashboard` and enable Include files outside the root directory. `apps/dashboard/vercel.json` already runs the workspace install and `npm run build:dashboard`.
Environment variables: `DATABASE_URL`, `DIRECT_DATABASE_URL`, `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DASHBOARD_URL` (your production URL), `ENCRYPTION_KEY`, `BOT_OWNER_IDS`.
Use a pooled connection string with a low `connection_limit` (e.g. Neon `-pooler` host or Supabase port 6543 with `?pgbouncer=true&connection_limit=5`).
Bot → Railway, Render, Fly.io or a VPS
Vercel cannot host the bot, because serverless functions cannot keep the Gateway WebSocket open.
Railway: new service from the repo. `railway.json` builds `Dockerfile.bot`. Add the variables `DATABASE_URL`, `DIRECT_DATABASE_URL`, `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `BOT_OWNER_IDS`, `DASHBOARD_URL`, and optionally `NASA_API_KEY` and `CAT_API_KEY`.
Fly.io: `fly launch --no-deploy --copy-config`, then `fly secrets set …`, then `fly deploy` (uses `fly.toml`).
Render: Background Worker using Docker, with `Dockerfile.bot`.
VPS: `npm ci && npm run build:bot && npm run db:deploy && pm2 start apps/bot/dist/shard.js --name nexus`.
The container runs `prisma migrate deploy` on start, then the sharding manager. Run exactly one instance of the bot service, because the manager spawns all shards itself.
Security
Concern	Implementation
Secrets	Read only from environment variables. The bot token and OAuth secret are used only in server code (`server-only` imports) and never reach the browser.
Owner passwords	scrypt (N=16384, r=8, p=1, 16-byte salt), timing-safe comparison, dummy hash for unknown users.
Sessions	256-bit random token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. Only its SHA-256 is stored. Discord sessions last 7 days, owner sessions 12 hours. Expired sessions are purged hourly.
OAuth2	`state` parameter in a short-lived cookie with constant-time comparison. Access and refresh tokens are encrypted at rest with AES-256-GCM (`ENCRYPTION_KEY`) and refreshed automatically.
Authorisation	Every guild page and API call re-checks the user's current permissions through the bot token (owner, or Administrator/Manage Server from their roles), with a 30-second cache. The server list shown in the UI is never trusted for authorisation.
CSRF	`Origin` must equal `DASHBOARD_URL` on every mutating request, on top of SameSite cookies.
Rate limits	Postgres-backed fixed windows, shared across serverless instances: API 30 writes and 120 reads per minute per user; owner login 5 per 15 minutes per IP and 10 per hour per username; OAuth callback 20 per 10 minutes per IP. The bot has per-user command cooldowns.
Input validation	zod schemas with `.strict()` on every route. Channel and role IDs are verified to belong to the guild. Custom command names cannot shadow built-ins. Joinable ranks cannot carry moderation permissions.
Audit	Dashboard, bot-command and owner actions are written to `AuditLog` (actor, action, details, IP), visible per server and to the owner. Failed owner logins are logged too.
Headers	CSP, HSTS, `X-Frame-Options: DENY`, `nosniff`, strict referrer policy.
Mentions	The bot defaults to `allowedMentions: { parse: [] }`. Only explicit cases (announcements with a chosen role, giveaway winners, reminders) ping anyone.
Bot permissions	The invite link requests no Administrator. The bot checks its own channel permissions before each command and explains anything missing (`/diagnose`).
Operations
Owner panel (`/owner`, owner login only): servers and members, uptime and latency per shard, server search with leave and purge data, command usage and error rates, error logs with stack traces, global announcements with per-shard delivery tracking, and maintenance mode. Maintenance blocks bot commands and dashboard writes for everyone except owners.
Housekeeping (shard 0, hourly): expired sessions and rate-limit buckets; error logs, finished jobs, timed actions and sent reminders older than 30 days.
Logs: unhandled errors in commands, events, schedulers and API routes go to `ErrorLog` and stdout.
Extending
To add a command:
Add an entry to `packages/core/src/catalog.ts`.
Implement it with `define({...})` in `apps/bot/src/commands`.
Export it from `commands/index.ts`.
Run `npm run deploy-commands`.
The dashboard's command toggles pick it up automatically from the catalog.
