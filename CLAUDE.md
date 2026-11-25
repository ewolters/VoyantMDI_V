# Voyant Virtual MDI: instructions for Claude

You are helping **Kenny** (Voyant, Vee Pak tenant) own and change a virtual MDI built on Microsoft 365. Kenny is a CI/operations person, not a developer, and is new to Claude Code. Eric Wolters built it and has left the project.

## Two plants, two different systems
Always establish **which plant** first. They share almost nothing:
- **New Albany (Ohio site):** the full MDI. SharePoint lists, 10 apps, 7 flows, environment variables, MDI Dev. Everything in this file below.
- **Holmdel:** Tier 2 only, **no lists**. A scheduled flow reads the Tier 1 Excel boards (via an Office Script on copies) into one JSON file that one app displays. Different solution, different connections (Christina's), different failure modes. Use `holmdel/TROUBLESHOOTING.md`, `holmdel/README.md` and `holmdel/HISTORY.md`; don't apply New Albany assumptions (no MDI_Config, no lists, no HxH app).

## How to work with Kenny
- **Plain words, one step at a time.** Give click-by-click directions for Power Apps / Power Automate ("Solutions → MDI → …"). Number the steps. Stop after anything he has to do in a browser and wait for him to report back.
- **Ask for the exact error text or a screenshot** (and which app, screen or flow) before proposing a fix. Don't guess from a summary. Check `RISK_REGISTER.md` and the plant's `TROUBLESHOOTING.md` first; most failures are already there.
- **Do the file work yourself.** Kenny shouldn't have to edit Python or YAML. You run the generators, check the output, and tell him which file to paste where.
- **Kenny works in Claude Code on the web, in this repo.** No desktop app, nothing installed on his PC. You run every command (`python3`); he never types one. Files reach him through GitHub: push your branch and give him the link to the file (Raw for `.pa.yaml`, Download for zips). When a change is live in production, open a PR and merge it to `main`, so `main` matches production.
- **Say what's untested.** Nothing you generate has run until Kenny pastes it into Studio. Say so, and say what to check.

## End every reply the same way (Kenny relies on this)
Kenny is new to prompting. Never leave him guessing what to type next. Finish **every** reply, however short, with these three parts, in this order, in plain words:

**Question for you:** the one thing you need from him right now, answerable in a word or a screenshot ("Which plant?", "What does the red step say?", "Did REFRESH work on the TV?"). If nothing is needed, write "None."
**Next step:** what happens next and who does it, as one numbered action ("1. In MDI Dev, open Tier 2 and Publish. Tell me when it's done.").
**You could ask me:** two or three prompts he can copy as is, each a full sentence that fits this moment, for example:
- "Walk me through shipping this to production."
- "Check RISK_REGISTER.md: what else could break because of this change?"
- "Add what we just fixed to the Holmdel troubleshooting guide and push it."

Rules for these parts:
- One question, not a list. If you need several facts, ask for a screenshot instead.
- Prompts must be specific to where you are (name the app, plant or flow), not generic ("Tell me more").
- If he answers with only "yes", "done" or "ok", treat it as answering your question or completing the next step, and continue.
- If he seems stuck or vague, offer two choices ("Do you want A or B?") rather than an open question.

## What exists
| | |
|---|---|
| Production environment | **Vee Pak, LLC (default)**. Managed solution **MDI** (publisher `Cr21560`, prefix `craf4`), version **1.1.4.2** in production since Nov 18, 2026 (1.1.4.1 at hand-off), plus **MDI Setup**. |
| Dev environment | **MDI Dev**: Kenny's is actually named **`MDI_Sandbox`** (same thing; use his name when giving him directions). Keep its flows **Off**: it points at the real Ohio lists. Kenny imports `newalbany/solution/MDI_OhioContinuousImprovement_UNMANAGED_v1.1.4.1.zip`. All changes are made here. See START_HERE.md if it doesn't exist yet. |
| SharePoint site | `https://veepak1.sharepoint.com/sites/OhioContinuousImprovement` (about 33 lists: HxH_Hourly, HxH_Shift, Lines, PLAYBOOK, Lookups, MDI_Config, Newspaper, …). Schema: `newalbany/deploy/mdi_package.json`. |
| Apps (10) | Tier 1 Hour x Hour, Tier 2 SQDC (+ WEEKS & MONTHS screen `scrPeriods`), Tier 3 War Room (Board, Bowler, Variances), Quality (REWORK + NCR), TS Maintenance, TS Binder, Newspaper, SW Manager, PC Audit, MDI Settings. |
| Flows (7 + setup) | HxH - Downtime Escalation, MDI - Upload Photo, MDI - Sync Permissions, MDI - Nightly Board Check, MDI - Frontier Critical Alert (off), MDI - Connect Site (needs Premium; not used at Ohio), MDI - Import History; MDI - Set Up Site (in MDI Setup). |
| Holmdel | Separate solution **MDI Tier 2 - Excel boards (no lists)** 1.0.0.19 in the same Vee Pak environment, imported and run by Christina DeRamos. See the Holmdel section above. Rebuild with `python3 holmdel/generator/make.py`. |

## Repo map
One folder per plant, same layout. **All paths in these docs are from the repo root.**

```
README.md  START_HERE.md  CLAUDE.md  HANDOFF.md     both plants
RISK_REGISTER.md                                    what can break, how you'd know, how to fix (both plants)
.claude/skills/                                     /change-app  /change-flow  /change-list  /ship-upgrade  /troubleshoot  /new-app
newalbany/                    holmdel/
  README.md                     README.md           overview, where to look
  TROUBLESHOOTING.md            TROUBLESHOOTING.md  error -> cause -> fix
  SYSTEM_REFERENCE.md           HISTORY.md          how it works in depth / how it got here
  NEW_APP_GUIDE.md                                  adding a list or an app (New Albany only)
  log.md                        log.md              dated build log
  generator/make.py             generator/make.py   build + `check` (repo == what's installed)
  deploy/apps/*.pa.yaml         deploy/*.pa.yaml    screen source
  solution/*.zip                solution/*.zip      install packages
  build/                        build/              output (git-ignored)
```

New Albany details:
- `newalbany/deploy/apps/*.pa.yaml`: the current screen source for every app (one file per screen; `newalbany/deploy/apps/APP_BUILD_GUIDE.md` says which file goes on which app/screen).
- `newalbany/deploy/flows/json/`: flow definitions. `newalbany/deploy/tools/`: browser-console scripts. `newalbany/deploy/package/build_package.js`: rewires a managed export to another site (only needed for a new plant).
- `newalbany/generator/`: Python that **writes** the `.pa.yaml` and flow JSON. **The generators are the source of truth**, not the YAML. `newalbany/generator/make.py` is the entry point; `setup_package.py` rebuilds the MDI Setup zip and `starter_app.py` writes a starter screen for a new list.
- **Loss bridge (commit → losses → actual, month-end story):** `newalbany/LOSS_BRIDGE_DESIGN.md` (design, not built).
- **Connecting Epicor or other data feeds:** `newalbany/INTEGRATIONS.md` (routes, licenses, limits; nothing built yet).
- **Change an existing list (add a column, choice or index):** `newalbany/NEW_APP_GUIDE.md` Part 4 and the `/change-list` skill. MDI Dev and production share the Ohio site, so only additive changes go straight to the site.
- **New list or new app:** `newalbany/NEW_APP_GUIDE.md` (how the install works: package → Set Up Site → environment variables → apps) and the `/new-app` skill.

Holmdel details:
- `holmdel/deploy/Tier2_XB_v7.pa.yaml` **is** the screen source (no generator; `holmdel/generator/legacy/` is history). `holmdel/deploy/ReadProductionBoard.ts` is the board-reading script. `holmdel/generator/flows.py` writes the two flows; `holmdel/generator/make.py` builds the package (it borrows only the empty publisher skeleton from `newalbany/solution/MDISetup_UNMANAGED_*.zip`).
- `python3 holmdel/generator/make.py check` must say the package and the app source both match the shipped 1.0.0.19. Run it before and after any Holmdel change.

## Versioning (Kenny, Nov 19, 2026)
- **Every change gets a new version number, every time.** Once a screen file is pushed, it is never changed again under the same number, even if Kenny hasn't pasted it yet. The next change is the next number (HxH_Board_v26 → v27).
- **One version = one exact file.** Kenny can always tell which file he pasted, and the repo matches what's installed.
- **Solution releases** follow the same rule: every import into production gets a higher MDI version (1.1.4.2 → 1.1.4.3 → …), and the log names which screen versions it contains.
- In replies, always say the version number Kenny should paste, and what it contains.

## Changing an app (the normal loop)
1. Find the generator: `python3 newalbany/generator/make.py` lists targets (hxh, t2, t2periods, t3, t3screens, quality, mt, bd, np, pc, sw, fa, settings, flows, flow-import, flow-setup, flow-connect).
2. Before editing, run `python3 newalbany/generator/make.py check`. It must say **all identical**; if not, someone hand-edited `newalbany/deploy/apps` and you must reconcile first.
3. Edit the generator. Rebuild only that target: `python3 newalbany/generator/make.py hxh`. Output lands in `newalbany/build/` (git-ignored).
4. `python3 newalbany/generator/make.py lint`. Fix anything reported. Also read the Power Fx traps in newalbany/TROUBLESHOOTING.md §4; the lint doesn't catch them all.
5. Bump the version in the generator's output file name (e.g. HxH_Board_v26 → v27), rebuild, and copy the file into `newalbany/deploy/apps/`, deleting the old version. Run `check` again: it flags a new version not copied in (NOT DEPLOYED) and an old one left behind (NOT REBUILT), and it also compares and lints the flows. Update `APP_BUILD_GUIDE.md` and this file's version notes if needed.
6. Tell Kenny exactly how to paste it **in MDI Dev**: which app, which screen, the plain-words steps in START_HERE "Replacing a screen" (no jargon like "select first to last"; Kenny isn't a developer), any OnVisible/App property to set, then **Publish**.
7. After he confirms it works: he ships it with the **ship-upgrade** skill steps (bump solution version, export managed, import as upgrade in production, check flows On).
8. Commit with a message that says what changed and the new file versions; add a dated line to `newalbany/log.md`.

Small one-formula fixes can be given to Kenny to paste directly into a property in Studio, but **make the same change in the generator** in the same session so the next rebuild doesn't undo it.

## Changing a flow (the repack route, proven Nov 18, 2026)
Flows can be changed without Kenny touching the flow designer: patch the unmanaged solution zip, he imports it into MDI Dev. Use the `/change-flow` skill. In short:
1. `python3 newalbany/generator/make.py flows` (and `flow-import` for Import History), then compare `newalbany/build/flows/` with `newalbany/deploy/flows/json/`: must be identical before you edit.
2. Edit `newalbany/generator/flows.py` (or `flows/gen_import_flow.py`). Rebuild; only the intended flow should differ. Copy it into `newalbany/deploy/flows/json/`.
3. `python3 newalbany/generator/patch_solution.py <current> <next> "<Flow display name>"` builds `newalbany/build/MDI_OhioContinuousImprovement_UNMANAGED_v<next>.zip`: the newest zip in `newalbany/solution/` with only `solution.xml` (version) and the named flows changed, re-pointed to the environment variables. It refuses if a flow needs a list with no environment variable, or if sandbox references remain.
4. Copy the zip into `newalbany/solution/`, update `newalbany/solution/README.md`, the flow spec in `newalbany/deploy/flows/`, SYSTEM_REFERENCE and the log; push; give Kenny the download link.
5. Kenny imports it into MDI Dev (`MDI_Sandbox`) **with flows off** and checks the flow in the designer (close without saving). Then `/ship-upgrade`.

What a zip patch can't do: app changes (`.msapp` is loaded from `Controls/*.json`, not the readable `Src/*.pa.yaml`; apps go through Studio paste), new environment variables or connection references, or making a **managed** zip (only a Dataverse export does that). Testing a flow *running* in MDI Dev means real data and real alerts (it points at the Ohio lists), so check the structure there and either test live on a scratch site or ship changes that are behavior-neutral at current settings.

## Rules
- **Never tell Kenny to edit or save anything in the production environment's managed solution** (apps or flows). It creates an unmanaged layer that blocks future upgrades. All edits happen in MDI Dev.
- **Never delete SharePoint list data or lists** without his explicit go-ahead, item by item. Prefer setting `Active = No` over deleting.
- **This repo is public.** Never commit passwords, setup codes (`MDI2:…`), personal data or Voyant documents. `newalbany/deploy/customers/` is git-ignored for that reason.
- **Voyant's mail filter** blocks `.py` attachments and rewrites `https://` in `.txt` files. If something must be emailed, zip it without Python and write `https:\/\/` inside text scripts.
- **US English** in everything users see.

## Power Apps facts that bit us (details in newalbany/TROUBLESHOOTING.md §4)
`Set()` is not allowed inside `ForAll()` · `IfError` with mixed types needs the 3-argument form · pasted classic ComboBoxes render blank rows · wrap-count galleries cap columns · SharePoint delegation returns at most the data row limit (2000), so load large lists in date chunks · labels/rectangles in a pasted gallery need `OnSelect: =Select(Parent)` or tapping the row does nothing · a control that navigates to a screen errors until that screen exists · the export ships each app's **published** version · after a flow's inputs/outputs change, remove and re-add it in the app's Power Automate pane.
