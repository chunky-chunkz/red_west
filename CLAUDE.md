# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`red_west/` is the Red West mod, which sits inside the Hearts of Iron IV user `mod/` folder. The parent folder (`..`) is launcher-managed:

- `../ugc_*.mod` are pointer descriptors for Steam Workshop subscriptions. The actual content lives under `C:/Program Files (x86)/Steam/steamapps/workshop/content/394360/<id>/`. Don't edit them; the launcher rewrites them.
- `../red_west.mod` is the launcher descriptor for this mod. It sits outside the repo.
- `docs/inverted_curtain_lore.html` is the design/lore document (in Russian). Treat it as the spec.

There is no build step, linter, or test suite. You test by enabling the mod in the HOI4 launcher and running the game with `-debug` (error log: `Documents/Paradox Interactive/Hearts of Iron IV/logs/error.log`).

## Red West ("Перевёрнутый занавес" / Inverted Curtain)

An alt-history submod for **Cold War Iron Curtain: A World Divided** (CWIC, workshop id `1458561226`). The premise: the Whites win the Russian Civil War in 1919 with full Entente intervention, and the intervention backfires into revolutions in France, Britain, and Italy, and later an economic blow to the US. Germany stays the bastion of reaction, and WWII and the Holocaust still happen. It's a world in 1949 where the red bloc is the industrial power and capitalism is playing catch-up. Section 13 of the lore doc ("Что это значит для CWIC") maps the lore to CWIC systems: `history/states` borders, CWIC ideology subtypes (Marxism-Leninism, revolutionary socialism, democratic socialism/pragmatic humanism, Maoism, reactionism, monarchism, nationalism, third way), and per-country paths that reference Kaiserreich/Kaiserredux.

Current state: only `descriptor.mod` (v0.1.0, `supported_version="1.20.1.0"`), `docs/` and this file. No game content has been written yet.

### Working against CWIC

- Read CWIC's files from the workshop path above before you write overrides. Match its tags, ideology names, idea/focus conventions, and scripted effects instead of inventing parallel ones.
- CWIC declares `replace_path` for `events`, `common/national_focus`, `common/ideas`, `common/decisions`, `common/country_tags`, `history/countries`, `history/states`, `history/units`, `common/on_actions`, `common/units`, `common/ai_*`, `map/strategicregions`, `map/supplyareas`, and others (see `../ugc_1458561226.mod`). Both `descriptor.mod` and `../red_west.mod` declare `dependencies = { "Cold War Iron Curtain: A World Divided" }` so Red West loads after it. Overriding a file means copying it with the **same relative path and filename**.
- CWIC's `supported_version` is `1.19.2.0`, but Red West targets `1.20.1.0`. Keep that in mind when engine behaviour differs.
- Russian localization for CWIC exists (`ugc_3333573139`). The lore is in Russian, so Red West localisation probably needs `l_russian` plus `l_english`. Files go in `localisation/<lang>/*_l_<lang>.yml`, saved as **UTF-8 with BOM**.

### HOI4 file conventions that bite

- Script files (`.txt`, `.gui`, `.gfx`) use UTF-8 **without** a BOM, but localisation `.yml` files need the BOM. PowerShell 5.1 `Set-Content` writes ANSI by default, so use the Write/Edit tools.
- `../red_west.mod` and `descriptor.mod` must stay in sync. The outer one also has `path=`.
- `docs/` and `CLAUDE.md` are ignored by the game but get uploaded on a Workshop publish.


# Red West — сабмод CWIC для HOI4
- Это сабмод. Файлы CWIC НИКОГДА не редактировать — только читать.
- Чтобы изменить файл CWIC: скопировать его в мод по тому же пути и править копию.
- Лор: docs/inverted_curtain_lore.html — сверяться перед любым контентом.
- Локализация: .yml в UTF-8 с BOM, l_english.
- После правок: я запускаю игру с -debug и присылаю logs/error.log.
- Маленькие шаги, один коммит на задачу.
