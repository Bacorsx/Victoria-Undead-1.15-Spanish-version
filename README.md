# Victoria Undead — 1.15 Fix & Spanish Translation

Fixes that make **[Victoria Undead](https://steamcommunity.com/sharedfiles/filedetails/?id=3387729608)** work on **Victoria 3 1.15**, plus a Spanish translation.

**Victoria Undead is the work of [DoctorFosterGloster](https://steamcommunity.com/id/DoctorFosterGloster/myworkshopfiles/?appid=529340).** All credit for the mod belongs to them. This repository only contains fixes to their mod, shared so the author can review them and, if they want, include them in Victoria Undead.

## Made with AI

These fixes were made **with the help of an AI assistant (Claude, by Anthropic)**: the analysis of what broke in 1.15, the code changes and the Spanish translation.

- Every change was checked against the game files of **Victoria 3 1.15.3**: triggers, effects, modifiers, laws, institutions, textures and events all exist.
- The author's logic was kept as-is. Only two small additions were made, both requested by players in the mod's comments.
- The Spanish translation was checked against the English files: all 389 keys, the same variables and balanced formatting codes.
- **Status:** statically checked against the game files; **not yet tested in a running game**.

AI can still make mistakes. Every modified file has a `.diff` in [`diffs/`](diffs/) so each change can be reviewed line by line.

## What's in this repository

| Path | Contents |
|---|---|
| [`CHANGES.md`](CHANGES.md) | Every problem, its effect in the game, the fix and the files involved |
| [`mod/`](mod/) | The complete patch, in the same layout as a Victoria 3 mod |
| [`diffs/`](diffs/) | One unified diff per modified original file |

## What it fixes (summary)

1. **Journal entries:** 1.15 replaced `complete`/`fail`/`timeout` with `outcome` blocks. Without this, the outbreak could never be contained or fail, reconstruction never ended, and the Apocalypse Designer never started the apocalypse.
2. **Laws removed in 1.15** (`law_no_police`, `law_no_health_system`, `law_no_colonial_affairs`, `law_peasant_levies`): replaced with checks on the matching **institution**. These work in the base game and with mods that add those laws back, such as The Great Revision and Community Mod Framework.
3. **Modifiers lasting ~150 years** (reported by a player): `normal_modifier_time` is measured in days, so `months = normal_modifier_time` lasted 152 years. Fixed in 11 places.
4. **Cleanup when the apocalypse ends** (player suggestion): remaining zombie modifiers are removed from the country and its states.
5. **Where the outbreak surfaces** (player suggestion): players get an event when the infection first appears in another country.
6. **Smaller fixes:**
   - the progress bar style;
   - the convoy modifier removed in 1.15;
   - a clash with the base-game harvest-condition on_action;
   - a stray brace in the random flags file;
   - an English text that mentioned the wrong thing.

The full details are in [`CHANGES.md`](CHANGES.md).

## How to use it

**For the author, to merge into Victoria Undead:** copy everything inside [`mod/`](mod/) into the Victoria Undead folder, **except** `.metadata/` and `thumbnail.png`, which belong to the separate patch. Replaced files start with a `# Victoria Undead - 1.15 Fix: ...` comment that can be deleted.

**For players, as a separate patch:** copy the `mod/` folder into `Documents/Paradox Interactive/Victoria 3/mod/`, rename it (for example to `victoria_undead_fix`), enable it in the launcher **after** Victoria Undead, and start a new game.

## Compatibility

- Does **not** overwrite any base-game file. It replaces 11 files of Victoria Undead and adds its own files with the `vufix_` prefix.
- No shared files or keys with popular mods: The Great Revision, Community Mod Framework, Tech & Res, Morgenröte, Power Blocs Expanded, Kuromi's AI, SRBE and Speculative Markets.

## Rights

Victoria Undead and its content belong to its author. This repository is shared so they can review the fixes; it grants no rights over the original mod. If the author asks, this repository will be taken down.

---

### Resumen en español

Arreglos para que **Victoria Undead** (de **DoctorFosterGloster**) funcione en Victoria 3 1.15, más una traducción al español.

- **Hecho con ayuda de IA** (Claude, de Anthropic).
- Comprobado contra los archivos del juego 1.15.3, **todavía sin probar en partida**.
- El detalle de cada cambio está en [`CHANGES.md`](CHANGES.md) y los diffs en [`diffs/`](diffs/).
- Todo el mérito del mod es de su autor.
