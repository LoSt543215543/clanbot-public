# 📋 ArtBot Changelog

All notable changes, new features, and bug fixes for ArtBot across every release are documented here.

---

## [v1.0.57] - 2026-12-01
### 🛡️ Full Discord Mod Suite, Server Logs, Protection & Web Dashboard Bridge
- **Moderation & Case Engine (`src/data/mod-db.ts`, `src/services/moderation-service.ts`):**
  - Added disk-persisted per-guild moderation settings, 6-character Case IDs, reports, appeals, staff applications, audit logs, channel locks, prohibited images, staff records, custom commands, giveaways, and reminders (`data/mod-data.json`) with atomic writes and mirror sync.
  - Added duration parsing, template variable rendering, predefined reason alias expansion, role/team-based permission delegation with strict admin locks (`/serverpurge`, `/lockdown`, `/unlockdown`), advisory escalation suggestions, re-punish confirmations, and timed unban/unmute expiry ticks.
- **25 Slash Commands & 8 Right-Click Context Menus (`src/commands/`, `src/commands/context-menus.ts`, `src/commands-list.ts`, `src/deploy-commands.ts`):**
  - Added `/warn`, `/warnings`, `/kick`, `/mute`, `/unmute`, `/unban`, `/note`, `/purge`, `/serverpurge`, `/cases`, `/case`, `/addproof`, `/userinfo`, `/report`, `/appeal`, `/lock`, `/unlock`, `/lockdown`, `/unlockdown`, `/staff`, `/tag`, `/giveaway`, `/remindme`, `/reminders`, and upgraded `/ban` (`ban.ts`, keeping stealth `!cb ban` prefix support).
  - Added 5 Message Context Menus (`Warn Author`, `Mute Author`, `Kick Author`, `Ban Author`, `Report Message`) and 3 User Context Menus (`View Warnings`, `View Cases`, `View User Info`).
- **Protection, AutoMod & Join Gate (`src/services/protection-service.ts`):**
  - Added honeypot trap channels, Discord token-leak filter (deletes leaks immediately without storing raw tokens), invite link filter with allowlist, PNG dHash + byteHash/sha256 prohibited image detection, Join Gate screening (`accountAge`, `noAvatar`, `advertisingName`, `suspiciousAccount`, `usernameFilter`, `botAdditions`, `unverifiedBots`), channel locks, and server-wide lockdowns.
- **Passive Server Logs, Staff Analytics & Utilities (`src/services/server-logs-service.ts`, `src/services/staff-tracking-service.ts`, `src/services/utility-service.ts`):**
  - Added 19 passive server log event listeners with audit-log executor enrichment.
  - Added Ticket Participation Points (largest-remainder distribution) wired into `src/utils/tickets.ts`, `src/commands/ticket.ts`, and `src/services/link-service.ts`, plus voice/message/mod-action tracking, tier comparison medians, promotion candidates, and UTC coverage gaps.
  - Added custom prefixed commands, interactive button giveaways, and scheduled reminders, plus internal HTTP bridge routes `/api/internal/mod/*` in `src/services/mod-bridge-routes.ts` and `src/services/poker-bridge.ts`.

---

## [v1.0.56] - 2026-11-22
### 📝 Restart-Safe `#link-*` Application Interviews & Ticket Reliability Fixes
- **Disk-Persisted `#link-*` Application Interviews (`src/data/database.ts`, `src/services/link-service.ts`, `src/index.ts`):**
  - Replaced the in-memory `ticketChannel.awaitMessages()` interview loop with persistent `activeInterviews` session tracking in `Database` (`getActiveInterview`, `setActiveInterview`, `deleteActiveInterview`, `pruneStaleInterviews`), preserving progress across bot restarts, crashes, and reloads.
  - Wired `handleInterviewMessage` into `Events.MessageCreate` with a per-channel `activeInterviewLocks` double-tap guard, attachment-only answer support, and persistent `cancel` support.
- **Immediate Staff Controls, Permission Safety & Embed Limit Protection (`src/services/link-service.ts`, `src/utils/tickets.ts`, `src/commands/ticket.ts`):**
  - Added the `Review Status` field and **Approve / Deny / Close with Reason** buttons directly onto `introEmbed` when a `#link-*` interview channel opens so staff always have action controls even mid-interview.
  - Deduplicated and cache-validated staff `permissionOverwrites` role IDs in both `executeLinkFlow` and `ticket_btn_create` to prevent duplicate role IDs (`adminRoleId === reviewerRoleId`) or `Unknown Role` errors on deleted roles.
  - Added `buildInterviewSummaryMessages` and `truncateText` to clamp field names (`<= 256`), field values (`<= 1024`), field counts (`<= 25`), and total embed characters (`<= 5500`), splitting long Q&As cleanly across overflow embeds with a plain-text + action-button fallback if embed dispatch fails.
  - Replaced hardcoded `.spliceFields(2, 1, ...)` calls with `updateReviewStatusField` and ensured `activeInterviews` cleanup across `app_btn_approve_`, `app_btn_force_`, `app_btn_deny_`, `ticket_modal_close`, `/ticket close`, and `Events.ChannelDelete`.
  - Added interaction error reply fallbacks for `clanreq_`, `ticket_`, and `app_` interactions plus a process-level `unhandledRejection` logger in `src/index.ts`.

---

## [v1.0.55] - 2026-11-22
### 🎰 ArtCasino Custom Bets, Modal Fixes & Donation Sync Protection
- **ArtCasino Custom Bet Modals, All-In & Safety Guards (`src/commands/artcasino.ts`, `src/services/duel-service.ts`):**
  - Restored `/gflash` registration in `src/commands-list.ts`, instant saved Brown Caps claim on `/link`, and All-In / Custom Bet (`0.25` step) wagering across ArtCasino.
  - Added missing button & modal submit handlers for **Blackjack** (`casino_custom_` / `casino_modal_bjbet_`), **Gamble Duel** (`casino_duel_custom_` / `casino_modal_duelbet_`), and **Solo Derby** (`casino_derby_solo_custom_` / `casino_modal_soloderby_`), plus an explicit `isBlackjackAction` filter so non-Blackjack buttons never trigger the Blackjack expired-hand screen.
  - Added the missing **All-In** and **Custom Bet** buttons to **Penny Slots** (`buildSlotsActionRows`), allowed custom Duel modal wagers above `MAX_DUEL_WAGER` (`allowCustom`), and enforced strict numeric (`/^\d+(\.\d{1,2})?$/`) modal wager parsing.
  - Clamped modal titles and `TextInputBuilder` labels to Discord's 45-character limit across `showCustomWagerModal` and `casinopot.ts`, clamped button labels to 80 characters, and updated `updateMsg` / `runSoloDerbyRace` to safely handle both message modals and standalone modals.
  - Added `soloDerbyInFlight` per-session locking to prevent double-click coin double-deduction and competing Solo Derby race loops.
- **Donation Synchronization, Flash Drop Cleanup & Updater Fixes (`src/services/donation-rewards.ts`, `src/commands/gflash.ts`, `src/services/auto-updater.ts`, `.github/workflows/sync-to-clanbot.yml`):**
  - Added a shared `withDonationLock` mutex and `diskCursor` (`id <= diskCursor`) deduplication across `checkClanDonations` and `claimPendingDonationsForUser` so overlapping ticks and `/link` claims cannot double-count ledger entries.
  - Cleaned up `activeFlashDrops` entries on claim and expiration (`gflash.ts`) and clamped flash drop button labels to 80 characters.
  - Fixed dot escaping in `getChangelogForVersion()` (`auto-updater.ts`) and skipped `sync-to-clanbot` runs when executing on `LoSt543215543/clanbot`.

---

## [v1.0.54] - 2026-11-06
### 🤎 Brown Caps Donation Tracker & Token Hot-Reload Fixes
- **Automatic `refreshToken` Hot-Reload & Direct API Fallback (`src/config.ts`, `src/services/headless-client.ts`):**
  - Added `reloadRefreshTokenFromDisk()` to automatically pick up the freshest `token.json` or `.env` token across `data/`, `/home/lost54321/artbot/data`, and `/home/lost54321/clanbot/data` without requiring a bot restart.
  - Updated `HeadlessOpenFrontClient.getValidJwt()` and `fetchClanDonations()` to hot-reload the cookie jar when `token.json` changes, fall back to direct Node `fetch` against `https://api.openfront.io` if headless Chromium fails, and log explicit HTTP status warnings.
- **Removed Silent Economy Gate on Donation Payouts (`src/services/donation-rewards.ts`):**
  - Removed the `economyLaunchedAt` gate inside `checkClanDonations()` so Brown Caps donations always convert and pay out whenever `donationRewardsEnabled !== false`.
- **Fixed `donationTracking` State Persistence & Startup Check (`src/services/donation-rewards.ts`, `src/index.ts`):**
  - Prevented `db.reloadIfChanged()` calls inside `db.getAccountByPublicId()` / `db.addArtcoins()` from overwriting `state.lastSeenId` and `state.donors` during donation payouts, and added an initial donation check 15s after bot startup.

---

## [v1.0.53] - 2026-11-05
### ⚡ Instant Blackjack Resolution & Card-Section Winner Badges
- **Removed Blackjack Waiting-Time Animations (`src/commands/artcasino.ts`):**
  - Removed all `setTimeout` delays and multi-step message edits during the Blackjack dealer's turn (`runAnimatedDealerTurn`).
  - Dealer hole-card reveal, draws to `17+`, and final payout settlement now happen **instantly in a single button response**, completely eliminating message-edit delays and mid-turn freezes while keeping the full card-draw log (`🃏 Dealer Play: Revealed ... ➔ Drew ...`).
- **Clear Winner / Outcome Badges in Card Section (`buildGameEmbed`):**
  - Added `— 🏆 WINNER!`, `— ❌ LOST`, `— 💥 BUST (LOST)`, and `— 🤝 PUSH (TIE)` badges directly on the **Dealer's Hand** and **Your Hand** (and **Hand 1 / Hand 2** on split hands) headers so players can immediately see which side won right in the card display.

---

## [v1.0.52] - 2026-11-05
### 🃏 1:1 Casino Blackjack Dealer & Split Aces Ruleset Alignment
- **True S17 Dealer Draw Rules (`src/commands/artcasino.ts`):**
  - Removed the early-standing check where the dealer stopped below `17` if its hand already exceeded the player's standing stiff total.
  - The dealer now strictly **hits on 16 or below (`< 17`)** and **stands on all 17s (`>= 17`)** regardless of the player's standing total, restoring the full dealer bust chance when standing on 12–16.
- **Standard Split Aces & Post-Split 21 Rules:**
  - Splitting a pair of Aces (`A, A`) now deals **1 card to each Ace** and stands both hands automatically.
  - A 2-card `21` achieved after a split now displays as `21` (paying `1:1` even money) rather than `21 (BLACKJACK!)`.

---

## [v1.0.51] - 2026-11-05
### 🃏 Blackjack Anti-Freeze Overhaul & Rate-Limit Protection
- **Eliminated Blackjack Table Freezes & Lockouts (`src/commands/artcasino.ts`):**
  - Merged the player action note and dealer hole-card flip into the initial button acknowledgment (`btn.update`), cutting out a redundant message edit and `1.1s` delay on every hand.
  - Prioritized interaction webhook edits (`btn.editReply`) over shared channel message edits (`message.edit`) during animated dealer draws to prevent hitting Discord's 5-edits-per-5-seconds channel rate limit.
  - Added synchronous `dealer_turn` state locking and a per-session `inFlightSessions` concurrency guard so rapid double-clicks on **Hit**, **Stand**, **Double Down**, or **Split** cannot race or launch duplicate animations.
  - Wrapped `runAnimatedDealerTurn()` in a guaranteed `try / finally` settlement block with final-frame retry and a 15-second `DEALER_TURN_STUCK_TIMEOUT_MS` watchdog so hands are always settled and removed from `activeGames` even if a Discord edit drops.

---

## [v1.0.50] - 2026-11-04
### ⚖️ Economy & ArtCasino Rebalance + Auto-Updater Fix
- **Match & Economy Adjustments:**
  - **FFA Win Reward:** `3.00 ArtCoins` per win
  - **Team Win Reward:** `0.75 ArtCoins` per win
  - **Brown Caps Conversion:** `600 Brown Caps = 1 ArtCoin`
  - **Raffle Extra Tickets:** Default lowered from `10` to `3 ArtCoins` per extra ticket
  - **Web Poker (`/poker`):** Default table buy-in lowered from `50` to `6 ArtCoins` (`1/2` blinds)
- **ArtCasino Fixed Preset Wagers (Removed `All-In` & `Custom Wager`):**
  - **American Blackjack:** Fixed preset wagers of `0.50`, `1.00`, or `3.00` ArtCoins (Max 1 Split per hand)
  - **Penny Slots:** Fixed preset spins of `0.25`, `0.50`, `0.75`, or `1.00` ArtCoin (`7️⃣7️⃣7️⃣` pays `25x`, `💎💎💎` pays `12x`)
  - **Solo Horse Derby:** Fixed preset wagers of `0.25`, `0.50`, `1.00`, or `2.00` ArtCoins at `3.6x` House Odds
  - **Gamble Duels & Multiplayer Derby (PvP):** Fixed preset wagers of `0.50`, `1.00`, `3.00`, or `5.00` ArtCoins (Hard cap of `6.00 ArtCoins`)
- **Release & Auto-Updater Pipeline:**
  - Fixed version stamping before bundle compilation and synced private release notes directly to `clanbot-public`.
  - Updated `applyUpdate()` so pre-compiled distribution archives are always extracted cleanly even on git-backed installs.

---

## [v1.0.49] - 2026-11-04
### ⚖️ Economy & ArtCasino Rebalance
- Rebalanced match win rewards, Brown Caps conversion rate, raffle ticket cost, and Web Poker default buy-in around the active server grinding baseline.
- Replaced uncapped `All-In` and `Custom Wager` modals with fixed preset wager buttons across `/artcasino`.

---

## [v1.0.48] - 2026-11-04
### 🛠️ Config Dashboard Overhaul, Blackjack Pair Splitting & Efficiency Cleanup
- Decluttered `/config` and `/cfg` into a 5-category navigation hub with in-place view refreshes.
- Added pair splitting (`✂️ Split`), smart dealer standing, and step-by-step dealer draw animations to Blackjack.
- Restored Clan Treasury Brown Caps donation polling (`donation-rewards.ts`).

---
<!-- prior entries -->

All notable changes, new features, and bug fixes for ArtBot across every release are documented here.

---

## [v1.0.40] - 2026-10-22
### ✨ Chat AI Attribution Footer
- Added subtle Discord subtext attribution (`-# researched/trained by ahbrakadabrah`) to AI ping responses.

---

## [v1.0.39] - 2026-10-22
### 🧠 Custom Discord Chat AI Model (Ping Responses)
- **Lightweight Hybrid Conversational + Markov AI Model**:
  - Trained on 409,835 Discord messages and 347,753 conversational pairs directly on the server (`discord_ai_model.json`, 16 MB).
  - Combines BM25/IDF contextual dialog retrieval (`40,000` indexed conversational pairs across `18,465` vocabulary terms) with a keyword-seeded Trigram/Bigram Markov language model (`106,000` trigram states and `24,246` bigram states).
- **Pingable AI Responses**:
  - Mentioning/pinging the bot (or replying to the bot with ping enabled) now generates contextual responses using the trained model while preserving `@Bot <command>` support for actual bot commands.

---

## [v1.0.38] - 2026-10-21
### 🏆 Live OFRatings Event Leaderboard Parsing
- **Fixed Event vs. Global Leaderboard**:
  - Resolved issue where `/link-ratings` previously defaulted to the worldwide Elo leaderboard (`dev.ofratings.com/api/v1/leaderboard`) rather than the active clan event.
  - Automatically detects configured OFRatings event URLs (`ofratings.com/events/<event-slug>`) and pulls the live tournament event standings (real tournament points, event games, event wins, and event rankings).
  - Matches the exact event scoring (e.g. 95.5 pts for TheBiff, 81.5 pts for Hau in the ART Halloween FFA Competition).

---

## [v1.0.37] - 2026-10-21
### ⚡ OFRatings Official Developer API Integration (`dev.ofratings.com`)
- **Direct dev.ofratings.com Integration**:
  - Wired `dev.ofratings.com/api/v1` as the default official API provider for external stats.
  - Automatically fetches the live global leaderboard from `https://dev.ofratings.com/api/v1/leaderboard?limit=10` when an API key is connected via `/link-ratings`.
  - Parsed native OFRatings `Player` models, mapping Elo ratings to leaderboard points, rank, win counts, and rated game history.
- **Player Profile Elo in `/stats`**:
  - Enriched `/stats` with live OFRatings Elo, rating tier (e.g. Diamond, Platinum), and global leaderboard rank when an external API key is connected.
- **Zero-Config Defaults**:
  - Automatically defaults `api_url` to `dev.ofratings.com/api/v1/leaderboard?limit=10` and `event_url` to `ofratings.com/leaderboard` upon providing an API key.

---

## [v1.0.36] - 2026-10-19
### ⚙️ Enhanced Parameter Parsing for Prefix Commands
- **Named Parameter Support**:
  - Added support for named parameters in prefix commands (`!cb pay user:@Logan amount:50`, `!cb pay user=@Logan amount=50`, `!cb pay --user @Logan --amount 50`).
  - Supports colon, equals, and flag syntax (`param:val`, `param=val`, `--param val`, `--param=val`, `-param val`).
  - Correctly preserves internal colons (e.g. `event_url:https://ofratings.com/events/10`).
  - Normalizes parameter keys with kebab-case and snake_case (`start-date`, `start_date`, `startdate`).
- **Quotes & Flag Handling**:
  - Properly unquotes values in double quotes, single quotes, or inline quoted arguments (e.g. `name:"Fall Championship"`, `name:'Tournament'`).
  - Handled standalone boolean flags (e.g. `!cb link-ratings --clear` or `!cb event --require_join`).
- **Positional & Mixed Mode Compatibility**:
  - Maintained full backwards-compatibility with positional arguments (e.g. `!cb pay @Logan 50`).
  - Supports mixed positional and named arguments with remaining unassigned parameters mapped in order.

---

## [v1.0.35] - 2026-10-19
### 🏷️ Command Rename: `/link-ratings`
- Renamed the OFRatings external API integration command from `/link-stats` to `/link-ratings` (with aliases `!cb link-ratings`, `!cb linkratings`, and `!cb linkstats`).
- Updated interactive button in `/config` dashboard Row 5 to `🔗 OFRatings / Link-Ratings`.
- Updated slash command registrations across all guilds and global deployment.

---

## [v1.0.34] - 2026-10-19
### 🌐 External Stats Integration (`/link-stats`) & Toggleable Scoring Engines
- **External Stats / OFRatings Event Connection**:
  - Implemented `/link-stats` (and `!cb link-stats` / `!cb linkstats`) command allowing server administrators to connect an external API key generated by OFRatings or third-party stats providers.
  - Supports configuring `api_key`, `event_url` (link to view/manage event on ofratings.com), `api_url` (custom JSON endpoint), and `scoring_mode`.
  - Built `fetchExternalEventStats()` in `src/services/external-stats.ts` designed to consume the JSON output shape (event link + current top 10 standings) while gracefully serving a placeholder view when standing by for the live feed.
- **Toggleable Scoring System**:
  - Made the tournament scoring engine instantly toggleable between:
    - **`Native ArtBot`**: Built-in 3-tier FFA points, win multipliers, active telemetry anti-cheat, and `/event` time windows.
    - **`External OFRatings`**: Event management link and live/placeholder Top 10 rankings feed.
  - Added one-click **`🌐 Scoring: OFRatings (Ext)` / `🏆 Scoring: Native (ArtBot)`** toggle button and **`🔗 OFRatings / Link-Stats`** configuration button in Row 5 of the `/config` interactive dashboard.
  - Updated `/leaderboard` and `/competition` to dynamically switch display formats based on the selected scoring system.

---

## [v1.0.33] - 2026-10-19
### ⚙️ Configurable Anti-Cheat: Minimum Tiles, Survival Time & Troop Attack Thresholds
- **Customizable Anti-Cheat Requirements**:
  - Added configurable anti-cheat parameters to `TournamentConfig`:
    - `minTiles`: Minimum peak tiles required before defeat qualifies (default: 100 tiles; initial spawn gives ~52 tiles).
    - `minSurvivalSeconds`: Minimum match survival time required before defeat qualifies (default: 60 seconds).
    - `minAttacks`: Minimum offensive attack troops sent (default: 1 troop).
  - Matches where the player achieved territory conquests or player kills are recognized as direct combat proof and always qualify.
- **Settings Dashboard Integration (`/config`)**:
  - Added dedicated **`🛡️ Anti-Cheat`** interactive button in Row 4 of the main `/config` settings dashboard.
  - Added dedicated interactive modal `cfg_modal_anticheat` allowing server administrators to customize minimum peak tiles, minimum survival time, and minimum attack troops directly.
  - Integrated 5th input into the existing `🏆 Tourney Scoring` modal (`cfg_modal_tourney`) allowing dual configuration from both entrypoints.
  - Main settings overview embed now clearly displays active anti-cheat thresholds under `🏆 Tournament Scoring & Anti-Cheat`.
- **Match Telemetry & Leaderboard Enhancements**:
  - Refactored `verifyGameParticipation` to cache full match telemetry (`PlayerMatchTelemetry`) per `gameId:publicId`, ensuring instantaneous re-evaluation when threshold settings are updated.
  - Fixed duplicate increment of `gamesPlayed` count on valid games and ensured disqualified matches do not count towards `gamesPlayed`.
  - Updated live leaderboard scoring rules description to display active minimum tiles and survival seconds.

---

## [v1.0.32] - 2026-10-19
### 🛡️ Competition Anti-Cheat: Active Gameplay & Anti-AFK Verification
- **Anti-AFK & Zero-Action Game Disqualification**:
  - Implemented `verifyGameParticipation()` in `OpenFrontApi` to inspect game telemetry and player statistics.
  - Automatically detects and disqualifies defeat games where a player joined a lobby but took no gameplay actions (e.g., joining an 80+ player game, never spawning or remaining idle, and collecting participation points).
  - Matches where a player sent 0 attack troops, conquered 0 tiles, achieved 0 kills, and never expanded beyond starting territory (<= 52 tiles) or died in early ticks without attacking are disqualified from awarding tournament points and counting towards games played.
  - Legitimate defeats where players actively attacked, expanded, conquered territory, or fought are preserved and scored normally.
- **In-Memory Anti-Cheat Caching**:
  - Added `gameParticipationCache` to cache verified game participation results by `gameId:publicId`, ensuring zero redundant network fetches during rapid leaderboard refreshes.
- **Leaderboard Telemetry Update**:
  - Updated `/competition` and `/leaderboard` rules description to clearly state: `Active gameplay required (AFK/0-attack excluded)`.

---

## [v1.0.31] - 2026-10-18
### 💸 Peer-to-Peer /pay & 🛍️ Customizable Clan Shop
- **Discord-Tied `/pay` Command**:
  - Implemented `/pay user:@mention amount:number` allowing clan members to transfer coins directly out of their balance.
  - Payments are tied directly to Discord accounts (`discordId`), eliminating any requirement for recipients to have an OpenFront public ID or linked account before receiving or holding currency.
  - Added robust validation: blocks self-payments, Discord bot payments, non-positive amounts, and insufficient balances.
  - Emits a clean transaction receipt embed showing sender, recipient, amount transferred, and real-time updated balances.
- **Interactive Clan Shop (`/shop`)**:
  - Implemented interactive `/shop` command displaying active clan inventory with item names, coin costs, descriptions, and role rewards.
  - Interactive `StringSelectMenu` lets members browse and purchase items with single-click ease.
  - Automatically awards configured Discord roles to the purchaser upon checkout with graceful error handling if role hierarchy restrictions apply.
- **Clan Shop Customization in `/config` Dashboard**:
  - Added `🛍️ Clan Shop` button to the `/config` main control menu.
  - Full inventory management sub-panel: view all items with enabled/disabled badges, item IDs, role bindings, and costs.
  - Interactive "➕ Add Item" modal with inputs for item name, coin cost, description, and optional Discord role ID to auto-assign.
  - Interactive selection menus to toggle active status or delete items with real-time UI refresh.
- **Command Access & Default Permissions**:
  - Integrated `pay` and `shop` into `ALL_BOT_COMMANDS` and `DEFAULT_ADMIN_COMMANDS` (unrestricted to everyone by default, customizable via `/config`).

---

## [v1.0.30] - 2026-10-18
### 🎟️ Cancelled Raffle Coin Refunds & Free Ticket Protection
- **Purchased Ticket Refunds on Cancel**:
  - In `/raffle clear` (and the Raffle settings panel Cancel button), cancelling an active raffle now automatically refunds all coins spent buying extra tickets directly back to members' balances.
  - Accurately tracks coins spent per user and computes precise refunds across single or multi-batch ticket purchases.
- **Free Ticket Protection**:
  - Free rank tickets (claimed from clan tiers) are strictly discarded upon raffle cancellation and are never converted into currency or refunded as coins.
  - Reports summary of total coins refunded and participant counts upon cancellation.

---

## [v1.0.29] - 2026-10-18
### ⚔️ Strict Free For All (FFA) Tournament Filter
- **Teams & Co-op Matches Elimination**:
  - Enforced strict Free For All (`g.mode === "Free For All"`) filtering in `getMemberCompetitionPoints()`.
  - Automatically filters out all Teams matches, Duos, Trios, Squads, Clan Wars, and any matches with non-empty `playerTeams` structures.
  - Ensures tournament and event scoring exclusively counts solo Free For All public matches.
- **Updated Rules & Embeds**:
  - Updated `/event` and `/leaderboard` scoring rules to state that matches must be official Public FFA matchmaking only.

---

## [v1.0.28] - 2026-10-18
### 🛡️ Instant Linking for Approved Members & Permissions UI Fix
- **Instant Linking for Existing Members**:
  - Verified that users who already hold the server's approved clan member role (`memberRoleId`) are recognized clan members; running `/link` will now proceed directly with linking their account, syncing clan roles, and updating stats without opening an unneeded review or application ticket.
  - Automatically resolves in-game clan join requests via headless client if an invite-only request is pending.
- **Command Access Permissions UI & Button Color Fix**:
  - Resolved greedy regex parsing in `cfg_toggle_` button interaction handlers that mistakenly captured page suffixes (e.g. `leaderboard_p1` instead of `leaderboard`), preventing button labels and green/red colors from toggling.
  - Added automatic database sanitization to remove any legacy corrupted keys with page suffixes (`_p\d+`), ensuring the permission switches update dynamically in real time.

---

## [v1.0.27] - 2026-10-17
### 🤖 Humans vs Nations (HvN) Match Filtering
- **Strict Exclusion of Humans vs Nations Bot Co-op**:
  - Identified that OpenFront categorizes "Humans vs Nations" matches as `type: "Public"` with `playerTeams: "Humans Vs Nations"`, allowing bot co-op matches to slip past the public filter.
  - Added explicit match filtering to automatically reject any match where `playerTeams` or `mode` includes "Humans vs Nations" (or HvN / bot variants).
  - Ensures event scoring strictly counts human PvP matchmaking games and prevents bot-farming of tournament points.
- **Updated Event & Leaderboard Descriptions**:
  - Updated `/event` and `/leaderboard` rule descriptions to state that Humans vs Nations matches are excluded from tournament scoring.

---

## [v1.0.26] - 2026-10-17
### 🚫 Strict Exclusion of Custom Games & Private Lobbies
- **Custom Game & Private Match Elimination**:
  - Identified that OpenFront flags player-created custom lobbies and password-protected games as `type: "Private"`, which were previously slipping through because only `Singleplayer` was filtered out.
  - Enforced strict `g.type === "Public"` filtering in `getMemberCompetitionPoints()`: all custom games (`type: "Private"` or any custom lobby flags) are now strictly rejected and cannot award event points or victories.
- **Transparent Match Eligibility Indicators**:
  - Added `🌐 Match Eligibility` to `/event` set and status embeds explicitly confirming that only official Public Matchmaking games count.
  - Updated the `/leaderboard` live and queued event descriptions to indicate `Public matches only (Custom/Private excluded)`.

---

## [v1.0.25] - 2026-10-17
### 🏷️ In-Game Clan Tag Requirement for Event Scoring
- **Mandatory Clan Tag Filtering**:
  - Enforced in-game clan tag verification on competition match processing: matches are only counted for tournament points if played under the server's configured clan tag (`[clanTag]`).
  - Matches played under other clan tags, without a clan tag, or while unaffiliated in-game are automatically excluded from event rankings.
- **Enhanced Event & Leaderboard Messaging**:
  - Displayed explicit `🏷️ Clan Tag Requirement` fields in `/event` creation and active status embeds.
  - Added clan tag requirement reminders to the `/leaderboard` scoring description and upcoming tournament embeds.

---

## [v1.0.24] - 2026-10-17
### 🏆 Tournament Scoring & Competition Leaderboard Fixes
- **Accurate OpenFront Games Tracking**:
  - Fixed competition scoring endpoint resolution: transitioned from deprecated/non-existent `/history` endpoint to the live `/public/player/:publicId/games` endpoint with cursor-based pagination.
  - Implemented exact game attribute parsing matching OpenFront's API schema (`start`, `totalPlayers`, `result === "victory"`).
  - Added robust match filtering: automatically filters out disconnected/incomplete games (`result === "incomplete"`), singleplayer bot games (`type === "Singleplayer"`), and games with $\le 1$ player.
  - Introduced smart 60-second in-memory games caching with historical depth tracking to maximize performance while minimizing API requests.
- **Enhanced Leaderboard Display & Member Tracking**:
  - Cross-references registered Discord participants and linked clan members against in-game roster snapshots so active tournament entrants are never omitted.
  - Refined leaderboard ranking: sorts strictly by tournament points descending, victories descending, and games played descending.
  - Formats active participants cleanly on the leaderboard, hiding clutter when members haven't played yet and displaying helpful fallback status messages.
- **Granular `/event` Command Access**:
  - Allowed all clan members to run `/event` to view current tournament schedule and registration status, while preserving admin-only restrictions on tournament modification options (`start_date`, `end_date`, `duration_minutes`, `clear`, etc.).

---

## [v1.0.23] - 2026-10-17
### 🔒 Command Access Control & Permission Verification Fixes
- **Resilient Member Permissions & Role Evaluation**:
  - Fixed an uncaught TypeError in `isGuildAdmin` and `canRunCommand` when handling Discord button interactions from uncached or API members (`member.guild.ownerId`, `member.permissions.has`, and `member.roles.cache.has`).
  - Added multi-format resolution supporting `GuildMember` instances, `APIInteractionGuildMember` objects, raw string/bigint permission bitfields, and direct role arrays.
- **Fixed Command Access Toggle Buttons in `/config`**:
  - Fixed button interaction routing in the Command Access Control dashboard so clicking command access toggle buttons cleanly updates command permissions in real time.
  - Optimized the layout of command buttons using 5 buttons per row (reducing rows from 5 to 3), preventing action row overflows and button cutoff.
- **Dynamic Permission Integration Across All Commands**:
  - Replaced hardcoded `isGuildAdmin` checks with dynamic `canRunCommand` checks across `setup`, `update`, `link`, `unlink`, and `reapprove`.
  - Removed hardcoded `setDefaultMemberPermissions` from `cfg` so custom admin roles configured in settings have full access.

---

## [v1.0.22] - 2026-10-17
### 📋 Inline Update Changelogs & File Integrity
- **Changelog Display on Update Completion**:
  - The `/update` (and `!cb update`) command now retrieves and displays the release notes and changelog bullets directly in the final confirmation message before the bot process restarts.
  - Formatted cleanly as a `📋 What's New in v<version>:` block, safely truncated to 1,000 characters to prevent Discord message length overflow.
- **Auto-Updater Changelog Preservation**:
  - Enhanced the file replacement step in `applyUpdate()` to automatically copy and update `CHANGELOG.md` alongside `tsconfig.json` and `dist/`.
  - Added `getChangelogForVersion(version)` to extract release-specific sections directly from `CHANGELOG.md` using regex parsing as an offline or fallback source.

---

## [v1.0.21] - 2026-10-17
### ⌨️ Prefix System Refinements & Dismiss Button Optimization
- **Default Prefix Changed to `!cb`**:
  - Changed default command prefix from `!` to `!cb` (e.g. `!cb help`, `!cb stats`, `!cb link`) to avoid collisions with other popular Discord bots.
  - Supports both `!cb <command>` and `!cb<command>` formats, as well as bot @mentions (`@ArtBot <command>`).
- **Dedicated `/prefix` Command**:
  - Added `/prefix [new_prefix]` (and `!cb prefix [new_prefix]`) allowing administrators to quickly inspect or update the server prefix directly from chat.
- **Config Window Deduplication**:
  - Excluded the dismiss button from `/config` / `!cb config` menus, eliminating the redundant button alongside the existing `❌ Close Window` control.
- **Universal Dismiss Button Support**:
  - Ensured all other prefix command replies (across initial replies, deferred edits, followups, and errors) include the `🗑️ Dismiss` button so callers can easily clean up bot responses.
- **Visual Prefix Button in `/config`**:
  - Added a dedicated prefix management button (`⌨️ Prefix: <prefix>`) directly on the main settings dashboard.

---

## [v1.0.20] - 2026-10-17
### ⚡ Instant Dual-Dispatch Command System & Ephemeral Help
- **Instant Prefix Command Support (`!command` & `@ArtBot command`)**:
  - Added support for prefix-based commands running alongside Discord slash commands.
  - Bypasses Discord's client caching and global command propagation delays, executing text commands instantly in chat upon deployment.
  - Supports default prefix `!`, bot @mentions (`@ArtBot command`), and server-customizable prefixes via `/config`.
  - Built an internal `MessageCommandAdapter` that seamlessly translates Discord text messages to the application command runner with positional and subcommand parsing.
  - Added interactive "🗑️ Dismiss" buttons on prefix command replies that mimic ephemeral behavior.
- **New Ephemeral `/help` & `!help` Command**:
  - Added a categorized command directory covering Account Linking, Stats & Ranks, Support Tickets, Clan Economy & Raffles, Events & Competitions, and Administration.
  - Strictly marked **ephemeral** on Discord slash commands so the help directory is visible only to the member who executed it.

---

## [v1.0.19] - 2026-10-17
### 🔗 Pre-Linking Member Support & Redundant Link Optimization
- **Self-Linking for Pre-Existing Members**:
  - Adjusted the redundant link prevention checks across `/link`, `/application panel`, and `executeLinkFlow` to specifically test `hasMemberRole && isAlreadyLinked`.
  - Server members who obtained the "Clan Member" role prior to the introduction of the linking system or through manual role assignment can now link their OpenFront account without encountering a roadblock.
  - Users who are both actively linked in the database and holding the member role remain gracefully blocked from redundant re-linking.
  - Full staff override functionality (`/link public_id:<id> user:<target>`) is preserved for admins and reviewers.

---

## [v1.0.18] - 2026-10-17
### 🔒 Ticket System Hardening & Link Flow Restrictions
- **Mandatory Reason Modal on Ticket Close**:
  - All close buttons across support and application tickets (`ticket-*` and `link-*`) now open a modal prompting for a mandatory closing reason.
  - Button labels updated to **`Close with Reason`** with a lock icon.
- **Mod+ Only Ticket Closure**:
  - Restricted ticket closure permissions strictly to server staff (Administrators, Manage Channels, Moderate Members, or configured Support / Reviewer / Admin roles).
  - Ticket openers and regular members can no longer close tickets.
- **New Slash Command**:
  - Added `/ticket close [reason]` allowing moderators to close any ticket directly from chat with a documented reason.
- **Transcript Logging**:
  - The closing reason, staff member, and timestamp are permanently recorded in the generated transcript log and transcript channel embed.
- **Redundant `/link` Protection**:
  - Prevented users who already possess the configured clan member role from using `/link` or submitting duplicate applications on `/application panel`.
  - Informs existing members that re-linking is redundant while preserving staff overrides (`/link public_id:<id> user:<target>`).

---

## [v1.0.17] - 2026-10-16
### ⭐ OpenFront Player Levels & Autonomous `/update` Installer
- **Live Player Levels & XP Progression**:
  - Integrated OpenFront's level and progression system into `/stats`.
  - Added live level badges (`👑 Legend (Lv. 100)`, `🎖️ Level X (Prestige Y)`, `⭐ Level X`).
  - Added dynamic 10-segment XP progress bars with current, needed, and total lifetime XP.
  - Automatically caches player level, prestige, and legend status in the database.
- **Autonomous `/update` Overhaul**:
  - Upgraded `/update` to autonomously handle Git pulls (`git pull origin main`) or release tarball fallback downloads.
  - Automatically generates `tsconfig.json` and patches `package.json` to prevent build failures on hosting providers (Railway, Render, Pterodactyl).
  - Automatically executes dependency synchronization (`npm install --omit=dev --no-audit --no-fund`).
  - Automatically deploys updated slash commands to Discord (`node dist/deploy-commands.js`).
  - Added real-time step-by-step progress edits in Discord before graceful reboot.

---

## [v1.0.16] - 2026-10-16
### 🚀 Linking System Overhaul, Application Panel & Hardcore Obfuscation
- **Unified Link Architecture (`LinkService`)**:
  - Centralized OpenFront ID verification, membership checks, in-game admission, and role assignment.
  - Added Discord `guildMemberRemove` listener to automatically strip clan roles and track left members.
  - Added Discord `guildMemberAdd` listener to restore linked roles if a departing member rejoins.
  - Added two-way clan auditing to cleanly separate transient API errors from actual clan departure.
- **Permanent Application Panel**:
  - Added `/application panel` for persistent, interactive self-service account linking and membership applications.
  - Customizable title, description, and button text configurable via `/application setup` and `/cfg`.
- **Bug Fixes**:
  - Fixed duplicate clan join request spam by adding idempotency caching.
  - Corrected raffle team-wins calculation logic.
  - Fixed tournament `/join` double counting.
  - Resolved headless browser client mutex deadlocks during concurrent requests.
- **Hardcore Cryptographic Obfuscation**:
  - Upgraded release pipeline to 4-stage polymorphic obfuscation: monolithic esbuild bundle → Pass 1 deep AST obfuscation → Brotli compression (q=11) → 64-byte rolling XOR → authenticated AES-256-GCM encryption with 10 split key shards and SHA-256 integrity check → Pass 2 VM loader armor.

---

## [v1.0.15] - 2026-10-15
### 🏷️ Dynamic Branding
- Replaced hardcoded bot names with dynamic, server-agnostic guild branding across all embeds, notifications, and logging.

---

## [v1.0.14] - 2026-10-15
### 🛡️ Licensing & Remote Stability
- Added remote server licensing validation and stability enforcement.

---

## [v1.0.13] - 2026-10-15
### 🔄 Background Auto-Updater
- Introduced automated 3-hour update checks with toggleable `/update auto_update:[true|false]`.
- Implemented robust semantic version comparison and persistent version tracking in `data/version.json`.

---

## [v1.0.12] - 2026-10-15
### 📡 Diagnostics & Telemetry
- Added automated developer diagnostic check-ins and environment validation.

---

## [v1.0.11] - 2026-10-15
### 🧹 Command Registration Cleanup
- Streamlined global and guild-specific slash command deployments to eliminate duplicate command entries in Discord.

---

## [v1.0.10] - 2026-10-14
### 👑 Administration Enhancements
- Added superadmin bypass list and management tooling for cross-server support.

---

## [v1.0.9] - 2026-10-14
### 🎖️ Rank Tier Customization
- Added `ranksIncludeTeamWins` configuration toggle, allowing server owners to decide whether team wins factor into rank role tiers alongside FFA wins.

---

## [v1.0.8] - 2026-10-13
### 📊 Statistics Accuracy & Parsing
- Prioritized live clan roster data for exact clan contributions.
- Improved player profile parsing across multiple game categories (Public, Private, Singleplayer, Ranked 1v1).

---

## [v1.0.7] - 2026-10-13
### 📑 Roster Pagination & Direct Profile Fallbacks
- Added multi-page fetching for large clans to retrieve up to 1,000 members via the OpenFront API.
- Enabled direct player profile lookups in `/stats` and `/sync` if a member is not yet in the initial cached roster.

---

## [v1.0.6] - 2026-10-13
### 🔍 Strict Player & Clan Verification
- Added cross-checks verifying that a player exists on OpenFront and is actively in the clan before granting roles or linking accounts.

---

## [v1.0.5] - 2026-10-12
### ⚙️ Headless Browser Isolation
- Protected browser evaluation contexts against node-scope identifier collisions and obfuscation variable clashes.

---

## [v1.0.4] - 2026-10-12
### ⚡ Instant Auto-Join for Open Clans
- Allowed instant automated account linking without opening ticket channels when a clan is configured as open with auto-join enabled.

---

## [v1.0.3] - 2026-10-12
### 📦 Monolithic Distribution Packaging
- Switched distribution builds to monolithic esbuild bundles with multi-pass code obfuscation.

---

## [v1.0.2] - 2026-10-11
### 📝 Open Clan Applications & Review Modes
- Added support for open clans, ticket interviews, and customizable review modes.

---

## [v1.0.1] - 2026-10-10
### 🛠️ Initial Refinements & Fixes
- Addressed initial edge cases in rank assignment, database schema synchronization, and Discord role caching.

---

## [v1.0.0] - 2026-10-09
### 🎉 Initial Release
- **Clan Stats & Roster Sync**: Automatic synchronization of OpenFront.io clan members, FFA wins, and team wins.
- **Automated Rank Roles**: Dynamic rank assignment based on customizable win thresholds.
- **Custom Economy (Artcoins)**: Server currency awarded for game wins, with admin minting, transfers, and balance checks.
- **FFA Tournaments & Competitions**: Automated point calculation based on game player counts and placements.
- **Raffles & Tickets**: Interactive raffle ticket purchases, countdowns, and automated winner drawings.
- **Interactive Configuration Dashboard**: Webhook and button-based `/cfg` dashboard for total server management.
