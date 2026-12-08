# Victoria Undead — fixes for Victoria 3 1.15

For: **DoctorFosterGloster**, author of [Victoria Undead](https://steamcommunity.com/sharedfiles/filedetails/?id=3387729608)

## About this package: made with AI

These fixes were made **with the help of an AI assistant (Claude, by Anthropic)**. The AI analysed what broke in 1.15, wrote the code changes and did the Spanish translation. What was done to keep it reliable:

- Every change was checked against the game files of **Victoria 3 1.15.3** (triggers, effects, modifiers, laws, institutions, textures and events all exist).
- Your logic was kept as-is. Nothing was redesigned, except the two small community requests marked below.
- Text keys, variables and formatting codes in the Spanish translation were checked against your English files: 389 of 389 keys, the same `[SCOPE...]` and `$...$` variables, and balanced `#...#!` codes.

AI can still make mistakes, so please review before merging. Every modified file has a `.diff` in the `diffs/` folder so you can see exactly what changed, line by line.

## How to use it

- **Option A, drop-in:** copy the files of the `mod/` folder (on GitHub) or of `victoria_undead_115_fixes.zip` into your mod folder, except `.metadata/` and `thumbnail.png`. It has the same folder layout as Victoria Undead. It replaces 11 of your files and adds 9 new ones, all prefixed `vufix_`. The header comment `# Victoria Undead - 1.15 Fix: ...` at the top of each replaced file can be deleted.
- **Option B, apply by hand:** read the `.diff` for each file in `diffs/` and apply only what you want.

## What was broken and how it was fixed

| # | Problem in 1.15 | Effect in game | Fix | Files |
|---|---|---|---|---|
| 1 | Journal entries use `complete`/`on_complete`, `fail`/`on_fail`, `timeout`/`on_timeout` | 1.15 removed that system in favour of `outcome` blocks: the outbreak could never be contained or fail, reconstruction never ended, and the Apocalypse Designer never started the apocalypse | Each block converted to an `outcome` (completion, failure, or `flags = { timeout }`) with the same triggers and effects. `je:<key>` links became `scope:journal_entry` | `undead_zombie_je.txt`, `undead_apocalypse_designer_je.txt` |
| 2 | `should_be_pinned_by_default` | Key no longer exists | `should_be_pinned_by_default_uninvolved_or_context` | same two files |
| 3 | `law_no_police`, `law_no_health_system`, `law_no_colonial_affairs`, `law_peasant_levies` (13 active uses) | Base game 1.15 removed these laws, so the checks error out. Popular mods (The Great Revision, Community Mod Framework) add the first three back | New triggers that check the **institution**: `vu_has_no_police = { NOT = { has_institution = institution_police } }`, and the same for health and colonial affairs. They work in vanilla and with those mods, because real laws grant the institution and the `law_no_*` ones don't | `zombie_buttons.txt`, `vicdead.txt`, new `vufix_compat_triggers.txt` |
| 4 | Military checkpoints button needed `NOT = { has_law = law_type:law_peasant_levies }` | The law no longer exists, so the button was always blocked | Condition removed | `zombie_buttons.txt` |
| 5 | **Modifiers lasting ~150 years** (community report on your page) | `normal_modifier_time` (1825) and `short_modifier_time` (913) are **days** in the base game (`script_values/event_values.txt`). Used as `months = normal_modifier_time`, they lasted 1825 months = **152 years**, or 76 years | 11× `months = *_modifier_time` → `days = *_modifier_time` | `zombie_decisions.txt` (4), `vicdead.txt` (2), `vicdead_spread.txt` (5) |
| 6 | **Cleanup when the apocalypse ends** (community suggestion) | Nothing removed the remaining zombie modifiers when an outbreak ended | New effect `vufix_clear_zombie_modifiers` (23 state and 7 country modifiers, each behind `has_modifier`), called from the end outcome of `je_zombies`. That outcome also runs through "End the apocalypse early" | new `vufix_effects.txt`, `undead_zombie_je.txt` |
| 7 | **Where the outbreak surfaces** (community suggestion) | When the outbreak starts in an AI country, other players only get a feed notification | After that notification in `vicdead_events.1011`, the origin state is stored in `global_var:vufix_origin_state` and every other player gets `vufix_events.1` ("Strange news from abroad": keep watch, or send doctors for +10 relations) | `vicdead.txt`, new `vufix_events.txt` |
| 8 | Progress bar uses `double_sided_bad = yes` | That look no longer exists | `progress_texture = progressbar_green.dds` + `background_texture = progressbar_bad.dds`. The 25 top-level `if` factors became `progress_condition`, so the journal panel lists them | `zombie_progress_bars.txt` |
| 9 | `country_convoys_capacity_mult` | Modifier removed in 1.15 | `building_port_throughput_add = -0.5`; English tooltip updated to match | `zombie_modifiers.txt`, `vicdead_loc_l_english.yml` |
| 10 | `zombie_code_on_actions.txt` redefines `on_harvest_condition_started_in_country` with an old copy | 1.15's version also handles earthquakes. Two `effect` blocks on the same code on_action clash | File emptied, so the base-game version runs and zombie outbreaks use the standard notification. If you need custom notifications, an `on_actions = { ... }` list instead of `effect` avoids the clash | `zombie_code_on_actions.txt` |
| 11 | `zombie_random_flags.txt` | Everything is commented out except a stray `}` on the last line, which is a parse error on load | Stray brace removed | `zombie_random_flags.txt` |
| 12 | English text | `notification_zombie_health_checkpoint_lost_desc` talked about military checkpoints | Now talks about emergency hospitals | `vicdead_loc_l_english.yml` |

## Translation added

- `localization/spanish/vufix_*_l_spanish.yml`: Spanish, all keys.
- `localization/*/vufix_events_l_*.yml`: texts for fixes 6 and 7, in English and Spanish.

The Spanish translation was made with AI and is not reviewed by native speakers yet.

## Left as you designed it

- In `zombie_progress_bars.txt`, `military_wage_level = high` appears twice (−1 and −2) and `very_high` has no factor. The second one may have been meant as `very_high`. It was not changed.

## Permission

If you'd rather include these fixes in your own mod, please do. That's the best outcome, and no separate patch is needed. If you prefer that a separate patch (which requires your mod) is published instead, it will credit you clearly, link to your page, and say it was made with AI. Nothing will be published without your OK.
