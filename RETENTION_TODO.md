# MapMinter — Retention Work: Master To-Do List

**The problem this all serves:** a new user mints coin #1 immediately (once it's radius-less), then
faces a **weeks-to-months gap** before coin #2 is even reachable — nearest other coinable city is
~31 km (Amsterdam) to ~122 km (Berlin). During that gap, every local action produces **visibly
locked inventory**: materials can't be spent (only 89 of 3,438 cities have a building, and joining
needs a coin from that city), and personalities show as anonymous silhouettes reading *"Collect a
coin from this personality's city to reveal their details!"* (`PersonalitiesScreen.js:285,646`).

**The strategy:** don't give more coins — make the one coin deep, turn every lock into a cost, and
give the gap its own daily loop with real rewards.

Repo: `jaspervham/traveltribe_new`. Branch: `claude/coin-collection-user-retention-xvkvzd`.

---

## Decisions already made (do not re-litigate)

| Topic | Decision |
| --- | --- |
| Landing tab | **Wallet stays** — it's the future home of coin sharing |
| First coin | **Radius-less** — every install mints in session 1; users learn the real mechanic afterwards |
| Guest wall | **Stays at coin #1** — the gap is long, so the account must be secured before the user disappears |
| Map polygons | **Not a bug** — polygons were generated from the circles |
| Population floor | **Unchanged** — lowering it would kill the "I entered a new city" kick |
| Coin art | **Generated on first visit** — *"you're the first one here, coin will be created shortly"* |

---

## P0 — Prerequisites (block everything else)

- [ ] **P0.1 — Instrument the funnel.** Add to `utils/analytics.js` callers: `app_open`,
      `location_permission_requested/_granted/_denied` (all 11 request sites),
      `coin_mint_blocked` (+`distance_km`, `nearest_city`), `onboarding_skipped`, and a
      `home_is_coinable` user property. Also `identify()` guests (`App.js:685` currently skips
      them) and write `lastActive` on `users/{uid}` so churn is observable server-side.
      *Nothing else can be judged without this.*
- [ ] **P0.2 — Server-validate rewards + re-enable Firebase App Check.** Material spawns are
      computed client-side via seeded RNG (`MaterialSearchScreen.js:240`) and App Check is
      commented out in `firebaseConfig.js`, so the backend accepts any client. **Must land before
      any quest reward ships**, or the gold faucet is an open exploit.
- [ ] **P0.3 — Ship push token collection.** Add `expo-notifications`, request permission, store
      tokens on `users/{uid}`. No tokens exist today, so the adoption clock starts the day this
      ships — do it early even if the sends come later.

---

## P1 — Quick wins (small, independent, ship anytime)

- [ ] **P1.1 — Fix the share link.** `HeaderMenu.js:164-172` currently shares a **closed-beta
      access-request URL** instead of a store link. One-line fix; it's leaking every organic install.
- [ ] **P1.2 — Auto-show the tutorial once.** `OnboardingScreen.js` explains every core rule and is
      currently reachable only via hamburger/FAQ/dismissible card. Add a `hasSeenTutorial`
      AsyncStorage flag and present it on first launch.
- [ ] **P1.3 — Fix permission-denied states.** Add a priming screen before the first prompt. Replace:
      the silent Frankfurt fallback (`ViewCoinsScreen.js:653-661`), the `{0,0}` globe
      (`MobileMapScreen.js:392-397`), and `MaterialSearchScreen`'s *"Failed to load map data"* —
      which never mentions location and leaves the screen stuck on "Preparing your map..." forever.
- [ ] **P1.4 — Add a day-1 achievement tier.** `achievements.json` first tiers are 5 coins /
      2 continents / **20 countries** / 100 materials. Add a tier-0 (first coin, first material,
      first personality, 5 materials) so session 1 ends with a completed badge.
- [ ] **P1.5 — Wire up or delete `parked_achievements.json`.** One orphaned achievement
      (`altitude_achiever`), imported nowhere, wrong JSON envelope.

---

## P2 — Quests + the economy *(the core gap fix)*

### The enabling discovery
**Gold has no faucet.** All four gold writes are paired player-to-player transfers
(`MaterialBankScreen.js:299/305`, `521/526`); the 10% sell fee is a pure sink. No signup grant, no
drop, no server mint. New users start at 0 with no path to earning any. **Quests become the faucet.**

- [ ] **P2.1 — Build the quest system.** Data model, rotation, progress tracking, claim flow.
      Server-validated (depends on P0.2).
- [ ] **P2.2 — Daily quests (3, ~10–20 min, guaranteed completion).**
      e.g. "Collect 5 materials" → small gold · "Find a personality" → small gold · "Cover 2 km
      while collecting" → small gold, occasional common/dye material.
      *Purpose: a guaranteed daily reason to open the app; feeds the existing `streakMetadata` streak.*
- [ ] **P2.3 — Weekly quest (1, needs ~4–5 active days).** Reward: 1 Rare material or a larger gold
      sum. Price against `PROGRESS_WEIGHTS` (Common 1.19 / Dyes 8.33 / Rare 25.0) so a weekly Rare
      reads as ~20× a daily Common.
- [ ] **P2.4 — Monthly "Expedition" chain → a better coin #2, never a free one.**
      Payoff: next new city mints at **+1 tier** (`utils/coinTier.js` already has
      First/Rare/Uncommon/Common) — a standalone reward, independent of any other new mechanic.
      *This is the key design move — it preserves the travel requirement and the arrival kick
      completely, while making the wait productive toward the thing being waited for.*
- [ ] **P2.5 — Reward-type rule.** Pay out gold and, occasionally, Rare materials.
      **Do not** headline common materials — they're 84% of drops and unspendable for ~97% of users;
      rewarding them reinforces the taunt.
- [ ] **P2.6 — Calibrate conservatively.** Quests set the entire money supply from zero. Far easier
      to raise payouts later than to deflate. The main matching sink is P2.7 (construction
      contributions) plus the existing auction house (buying materials/personalities, 10% sell fee) —
      thin sinks, so watch for inflation and be ready to add more if quests are the only faucet.
- [ ] **P2.7 — Unlock the material sink.** Let anyone contribute materials to *any* open construction
      party; keep the coin-of-that-city requirement only for **creating** one
      (`ConstructionListScreen.js:503-507`). Turns 89 buildings into a global co-op. *Smallest change
      with the largest effect on the gap.*

---

## P6 — Push sends (depends on P0.3)

- [ ] **P6.1 — Local triggers first.** "Your area refreshed" (cells respawn every 6 h —
      `getGeoblockTimeSlot:230`), "day 6 streak — don't lose it", "a personality appeared near you".
      *Worth more than the travel-arrival push: fires for 100% of users daily rather than a handful
      of times a year.*

---

## P7 — Social

- [ ] **P7.1 — Traveller visits.** `cityCoinCounts` already tracks who minted what. Notify + small
      reward when someone else mints *your* city — makes the home coin feel inhabited during a quiet month.
- [ ] **P7.2 — City guilds.** Leaderboard among owners of your city's coin. Instant peer group for a
      1-coin user.
- [ ] **P7.3 — Guild commissions.** Daily board of material requests from other players. Social,
      daily, consumes inventory.

---

## P8 — Flagged, not scheduled

- [ ] **P8.1 — No monetization exists.** No IAP, subscriptions, or ads; gold can't be bought. ROI on
      ad spend is undefined until this is decided.
- [ ] **P8.2 — Verify the live gold supply.** If gold was seeded manually into Firestore, the supply
      exists but is still un-replenishable. Confirm against production data.
- [ ] **P8.3 — Check for a depressed material economy.** With the building sink locked for ~97% of
      users, nearly everyone sells and almost nobody buys; `scheduledCalculateTradeRates` derives
      prices from trade volume, so prices may have cratered. Verify against live data.

---

## Suggested order

**P0.1 → P1.1/P1.2/P1.3/P1.4 → P2.7 → P0.2/P0.3 → P2.1-P2.6 → P6.1 → P7.1/P7.2/P7.3 → P8.1/P8.2/P8.3.**

P2.7 (unlock the material sink) is deliberately early: it's a few lines, needs no new systems, and
is the highest impact-to-effort item on the list. P8.2/P8.3 are worth checking early too since they
directly affect how P2's quest rewards should be calibrated.

## Verification

| Claim | Check |
| --- | --- |
| No gold faucet | `grep -rn "gold:" screens/ utils/ travelmem-functions/` → only 4 transfer lines |
| Personality reveal gate | `PersonalitiesScreen.js:285,646` |
| Party join needs city coin | `ConstructionListScreen.js:503-507` |
| One party per city | `ConstructionListScreen.js:333-346` |
| 89 buildable of 3,438 mintable | `building_images_metadata.json` `cities` count; unique `city_identifier` in `airports.json` |
| Material respawn 6 h | `getGeoblockTimeSlot`, `MaterialSearchScreen.js:230-236` |
| Rarity weights | `utils/materialDropRates.js` — `PROGRESS_WEIGHTS`, `RAW_COMMON/DYE/RARE` |
| Zero push | `grep -c expo-notifications package.json` → 0 |
