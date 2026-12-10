# 📝 TODO

## ⏰ ItemBuilds on a schedule

Add `uv run ItemBuilds schedule` to register a Windows Task Scheduler job, so guides stay fresh without running the tool by hand.

- Run daily and/or at logon. Make the frequency an option, e.g. `--daily` / `--at-logon`.
- The task runs `uv run ItemBuilds` in the repo folder. Use the full path to `uv.exe`, because the Task Scheduler `PATH` is minimal.
- Use `schtasks /Create ... /F`, so running the command again updates the task instead of failing.
- Add `uv run ItemBuilds unschedule` to remove the task.
- Logs: the task has no console, so also write loguru output to a rotating file, e.g. `ItemBuilds/.temp/logs/`, to show what a background run did.
- The old `ItemBuilds-D2PT-Scrape/create_scheduled_task.bat` (deleted, still in git history) did this with a `.bat` file and screenshots of the Task Scheduler UI. Look there for the settings that worked.

## 🧠 Ability and talent stats in the guides

Put the popular skill order and talent picks into each hero guide as **hover text only**, not as the guide's suggested build, so Dota doesn't push those choices when leveling up.

- Where: the guide's `ItemTooltips` section (already in our guides, currently empty). Attach the text to an item that's always in the guide, e.g. a Tango in "Consumables": hovering it shows the stats.
- What to show, e.g.:
  - Skill order for the first levels: `Q W Q E Q R ...`
  - Talents per level with pick rates: `10: +20 Attack Speed (62%) / +200 Health (38%)`
- Data sources: D2PT (check if its hero pages have an ability/talent endpoint like `item-overview`), else Stratz (`heroStats` has ability and talent stats, and we already have a token and client).
- First check that Dota really shows `ItemTooltips` text in the guide UI, how long it can be, and whether line breaks work.
- Leave the guide's own ability build (`AbilityBuild`, if any) untouched.

## 🔍 Dota Plus hero XP (research, parked)

Goal: read the Dota Plus level/XP of every hero through steam.py, e.g. for a stats tool. Parked on 2026-12-10, because nothing simple gives it.

All tests ran **without an active Dota Plus subscription** (it had lapsed). Some results, like the 0 and capped XP values below, may look different with Plus active.

What was checked:

- **Login data (SO cache):** no hero XP. The only per-hero items are Hero Relics (item def_index 647: hero ID in attribute 428, relic counters in attributes 1-8 and 31-36), and only for heroes that have relics. Type 2010 objects are `CSODOTAPlayerChallenge` (Plus quests).
- **Published GC requests:** none return XP for all heroes. `GetHeroStandings` has wins/averages only, `GetAllHeroProgress` is the All Hero Challenge, `HeroGlobalData` is global stats. The full per-hero list (`CMsgLobbyPlayerPlusSubscriptionData.hero_badges`) only goes from the GC to game servers.
- **Profile featured heroes** (`ProfileResponse.featured_heroes[].plus_hero_xp`): always 0 now. `ProfileUpdate` (8270) answers success but doesn't change the heroes. Testing it reset the old profile's background item and hand-set featured heroes.
- **Match metadata** (`.meta.bz2` from `DetailedMatch.metadata_url`): `CDOTAMatchMetadata.Team.Player.hero_xp` (field 31) is there for every player, matched by `player_slot`. Without Plus it read 2749 for a level-30 hero in three matches months apart: exactly the most XP a hero can have at level 5, the non-subscriber cap. Valve keeps these files only for about a week: older ones come back as HTTP 200 with data that isn't bz2. Stratz's `MatchPlayerType.dotaPlusHeroXp` most likely comes from this field.
- **Stratz** `player.dotaPlus`: a leaderboard, only for high hero levels.
- **Showcase** (`ClientToGCShowcaseGetUserData`, 8886): `CMsgShowcaseItem_Hero.Data.plus_hero_xp` exists but only for heroes placed in the Showcase. Not verified, because the Showcase had no heroes.

If coming back:

- With Plus active: re-check the metadata `hero_xp` (play a match, read its `.meta` within a week), featured heroes and the Showcase.
- Cheap: put a hero with known Plus level into the Showcase and read it.
- Real answer: log the game's GC traffic with NetHook2 (SteamKit) while opening the hero grid, to find the request the client actually uses. Check that NetHook2 works with the 64-bit Steam client first.
- Add any new GC messages through the fork's `scripts/update_dota2_protobufs.py`. Messages defined ad hoc in a script lost their fields when steam.py parsed them.
