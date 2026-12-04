# Privacy Policy — Pi (π)

**Last Updated:** December 4, 2026

This Privacy Policy explains what data **Pi (π)** (Discord Bot) and the **Pi (π) Web Dashboard** collect, how it is processed in memory or stored, how long it is kept, and how you can request deletion.

> **Core Privacy Commitment:** Pi (π) operates on strict data minimization. Regular server chat messages are **never** stored permanently in our database, **never** sold, and **never** used to train AI models. Optional message-content scanning runs strictly in bounded volatile memory (RAM) with short automatic expiration.

---

## 1. Scope

This policy applies to the Pi (π) Discord application ("the Bot") and its companion web interface ("the Dashboard"). By inviting Pi (π) to a Discord server, running its commands, or signing in via Discord OAuth2 on the Dashboard, you acknowledge the data practices described below.

Pi (π) processes Discord platform data strictly to provide server security and moderation features: AntiNuke protection, RoleGuard, Seal isolation, Emergency Lockdown, Honeypot (Bait Channel) anti-scam defense, optional AutoMod auditing, Sticky Roles, and on-demand configuration guidance (SetupAI).

---

## 2. Persistent Data Stored in Our Database (MongoDB Atlas)

We store only the minimum operational identifiers (Discord Snowflakes, numeric configuration flags, and bounded security metadata). We do **not** store regular server conversations or bulk message transcripts in MongoDB.

| Collection / Category | Data Stored | Purpose | Retention / Auto-Deletion |
| :--- | :--- | :--- | :--- |
| `guild_settings` | Guild ID, log channel IDs, Admin / GoatAdmin / Role IDs, AntiNuke / RoleGuard / AutoMod / Seal / Sticky configuration flags, embed color | Enforce per-server security rules and Dashboard settings | Kept while configured; deleted upon server reset or deletion request |
| `seal_punishments` & `lockdown_snapshots` | Guild ID, Target User ID, original Role IDs, channel permission overwrite snapshots | Restore exact roles and channel permissions after Unseal or Lockdown ends | Deleted immediately upon Unseal or Lockdown restoration |
| `sticky_roles` | Guild ID, Member User ID, non-privileged Role IDs, leave timestamp | Opt-in Sticky Role feature (OFF by default) to restore roles on rejoin | Deleted immediately on rejoin, or auto-purged after **210 days** |
| `honeypot_*` & `sseal_backups` | Bait channel ID, punishment settings, whitelist IDs, scheduled unban timestamps, incident metadata | Stop compromised accounts spamming scam links in the Bait Channel and support Undo | Incident logs auto-deleted after **90 days** (MongoDB TTL); pending unbans deleted once executed |
| `web_audit_logs` & `discord_activity_logs` | Guild ID, Actor User ID, action category, setting diff (`before -> after`), short summary (`< 2 KB`), timestamp | Accountability logs for Server Owners and Admins in the Dashboard Log Center | Auto-deleted by MongoDB TTL: **60 days** (web audit) and **30 days** (Discord activity) by default |
| `setupai_sessions` | Guild ID, temporary private Channel ID, opener User ID, activity timestamps (**no chat text**) | Ensure orphaned private SetupAI channels are automatically deleted after bot restarts | Deleted immediately when the room closes (maximum **12 minutes** idle) |
| `bot_guilds` | Guild ID, server name, icon hash, shard status | Match manageable servers in the Web Dashboard and display aggregated server count | Removed automatically when the bot leaves the server |

---

## 3. Ephemeral In-Memory Processing (RAM Only & Privileged Intents)

To protect communities from raid and phishing vectors while honoring Discord's privacy expectations, message content is processed exclusively in volatile memory (RAM) and is never persisted to disk or database:

- **Opt-In AutoMod Cache (OFF by default):** Only when a Server Administrator explicitly enables AutoMod, Pi (π) keeps up to **300 recent messages per server** in RAM for at most **20 minutes** (bounded globally across the bot). Cached entries are automatically evicted after 20 minutes, immediately when AutoMod is disabled, or when the bot leaves the server.
- **Purpose of Message Content Inspection:** Used strictly to:
  1. Detect phishing and scam URLs hidden in regular messages, embeds, webhooks, and Discord Message Forwarding snapshots (`message_snapshots`).
  2. Mitigate spam bursts and External-App raids.
  3. Post deleted or edited message evidence solely to the server's own designated Discord moderation log channel.
- **Honeypot Message Index (IDs Only):** When the Bait Channel is active in non-ban modes, Pi (π) indexes only message IDs and timestamps (never plaintext text) in RAM for up to **12 hours** to clean spam from compromised accounts.
- **Purge Audit Summaries:** When a moderator runs `/purge` or `?purge`, summaries of removed messages are forwarded solely to the server's configured Discord log channel and are never saved in our database.
- **Server Members & Audit Logs:** Member role lists and Discord Audit Log events are evaluated in RAM to enforce AntiNuke, RoleGuard, Seal isolation, and Sticky Roles.

---

## 4. SetupAI Configuration Advisor & Google Gemini API

SetupAI (`/setupai` or `?setupai`) is an optional, **read-only** security configuration advisor restricted to the Server Owner and designated GoatAdmins inside a private, temporary channel at the top of the server:

- **What is sent to Google Gemini:** Only (1) questions explicitly typed by the authorized administrator inside that SetupAI room, and (2) a read-only structural snapshot of server settings (bot permissions, role names/positions/permission flags, `@everyone` safety flags, and active Pi (π) rule states).
- **What is NEVER sent:** Pi (π) strictly excludes server member lists, general server chat history, user Direct Messages, and messages from other channels.
- **Stateless & Ephemeral:** Requests use the official Google GenAI SDK with `store=False` so conversation state is not retained on Google's Interactions storage. In-memory conversation context is capped at 16 steps and wiped as soon as the channel closes (manually or after 12 minutes of inactivity).
- **Precaution:** Because Discord allows members with the platform `Administrator` permission to view private server channels, never share passwords, bot tokens, or sensitive personal data in SetupAI.

---

## 5. Web Dashboard Authentication & Cookies

When signing in to the Web Dashboard, Pi (π) uses Discord OAuth2 with only the `identify` and `guilds` scopes to read your Discord User ID, username, avatar, and list of servers you manage.

We set one strictly necessary session cookie (`seal_session`) signed with HS256 JWT (`HttpOnly`, `SameSite=Lax`, `Secure` in production), expiring after **7 days** or immediately on logout. We do not use advertising cookies or third-party tracking analytics.

---

## 6. Third-Party Infrastructure (Subprocessors)

- **Discord Inc.** — Bot Gateway, REST API, Audit Logs, and OAuth2 authentication.
- **MongoDB Atlas** — Managed cloud database for server configurations and TTL-bounded audit logs.
- **Google LLC (Gemini API)** — On-demand SetupAI advisory processing (`store=False`).
- **Railway & Vercel** — Cloud hosting for the bot backend and Web Dashboard.

---

## 7. Security Safeguards

- Read-only MongoDB access on the Web Dashboard; all configuration changes pass through authenticated Bot API endpoints with API keys, optional HMAC-SHA256 timestamped request signing, and server-side permission checks.
- Fail-closed production session signing (`>= 32`-character secret) and OAuth2 CSRF `state` verification.
- Immediate revocation of both Discord bot privileges and Web Dashboard write permissions whenever an administrator is Sealed.

---

## 8. Your Rights & Data Deletion

- **Self-Service:** Server Owners can disable any opt-in module (`AutoMod`, `Sticky Role`, `Bait`, `AntiNuke`) or kick Pi (π) from their server at any time to immediately halt data processing.
- **Deletion & Access Requests:** Any user or Server Owner may request access to or permanent deletion of stored data associated with their Discord User ID or Guild ID. Verified requests are fulfilled within **14 days** (and never later than **30 days**).

---

## 9. Children's Privacy & Policy Updates

Pi (π) is intended solely for users who meet Discord's minimum age requirement (13+, or the applicable local digital consent age). We do not knowingly collect data from children below that age. Material updates to this policy will update the **Last Updated** date above.

---

## 10. Contact

To submit privacy inquiries or data deletion requests, please contact the Pi (π) developer:

- **Email:** `maitrongphong2@gmail.com`
- **Discord Developer ID:** `1161233008888660008`
