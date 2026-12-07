# 2.0.0 redesign — design

Approved on 2026-12-07 from the clickable canvas (Instances, Mods, Review & apply).
Canvas: https://claude.ai/artifact/8dD5fZ9jUZbZPgAkM2LNXa

## Intent

Make the Manager calmer and easier to scan without losing a feature. Keep the Awake identity
(K2D, navy, blue `#2563eb`); drop the glass look. Ships as version 2.0.0.

## Goals

- Flat, layered surfaces instead of glass, blur, gradients and glow.
- Blue only for primary actions, selection and the active nav item.
- Status colours only for real states.
- Instance navigation appears only when an instance is open (no disabled nav items).
- The draft is always visible while building it (Mods, Browse), with one way to Review & apply.

## Non-goals

- No backend, session or draft-model changes. Every current action stays reachable.
- No new features beyond the instance switcher menu (it reuses the existing context menu).

## Anti-goals

- A feature, notice or keyboard shortcut that disappears in the restyle.
- Status colour used as decoration.

## Look (tokens)

| Use | Value |
|---|---|
| App background | `#070d18` |
| Title bar | `#050a13`, bottom border `#131f35`, height 40px |
| Sidebar | `#09111f`, right border `#131f35` |
| Cards / panels | `#0b1526` (tables, review cards), `#0d182b` (instance cards) |
| Raised control | `#0f1b2f`, border `#22324f` |
| Borders | `#131f35`, `#16233b`, `#1a2843`, `#1c2b45`; hover `#2b3f62` |
| Hover fill | `#14233d` |
| Text | `#e6edf7`; secondary `#9fb0c8`; muted `#8193ad` / `#8fa1bb` |
| Accent | `#2563eb`; soft fill `rgba(37,99,235,.18)`; accent text `#87a9f4` |
| States | ok `#6ee7b7` on `rgba(52,211,153,.12)`; running `#7dd3fc` on `rgba(56,189,248,.12)`; error `#fca5a5` on `rgba(248,113,113,.12)`; warn `#f2c36b` on `rgba(245,158,11,.12)` |
| Radii | 6 / 8 / 10 / 12 |

Headings: h1 26px/600. Body 14px. No uppercase tracked labels.

## Screens

**Title bar.** Logo 20px, "Modpack Manager" (13px/600) + version (12px muted), back/forward
(32px), spacer, work and update pills, Windows-style window buttons (46×40, close hovers red).

**Sidebar.** Top: instance switcher (avatar, name, "1.21.1 · NeoForge", up/down chevrons) that
opens a menu of instances plus "Open library". With an instance open: Mods (count), Browse,
Review & apply (draft badge in accent), Files, History (running-work badge), Export. Then a
"Library" label and Instances (count), Get modpack, Projects (count). Bottom: connection chip
(dot + text, tone by state), retry when needed, settings button. Browse shelves move into Browse.

**Instances.** Header: "Install modpack" (secondary) then "Create instance" (primary). Search +
installation picker + count. Card: avatar 44, name, "version · loader", status chip; chips row
(mod count, pack, draft changes, shared, identity conflict); no folder path. Footer: "Manage"
text link or the blocked reason, Play (or Open in Launcher) secondary, ⋯ menu.

**Mods.** Header: subtitle "{count} files in {name}", refresh icon, "Check for updates",
"Update all (N)" (accent-tinted). Filter row: underline tabs with counts, search (narrow), source
select. Table: checkbox · mod (avatar, name, flags, file) · version (installed → available, draft
tags) · on/off switch. Source and dependency columns move to the details panel (a dependency
problem keeps an icon in the row). Row click opens details: status box first (in draft + Undo /
update available + Add to draft / up to date / unknown file), facts (Installed, Source, File …),
actions (Pin, Disable/Enable, Exclude, Change version, Remove in red), dependencies.

**Draft tray** (Mods and Browse mods). Full-width bar at the bottom: "N changes in draft" (or
"Draft is empty") + "Nothing changes until you apply.", one chip per change (verb in its colour +
name + remove ×), "Discard draft" (asks first), solid "Review & apply".

**Browse.** Underline tabs Mods / Resource packs / Shaders at the top of both Browse screens.

**Review & apply.** Stepper (Build draft → Check plan → Apply). Left: "Your draft" list with
"Check plan" while no current plan; "Resolved plan · N changes" grouped by action with
"Check plan again"; optional dependencies; conflicts, manual downloads, progress. Right:
"Things to check" (plan issues, files changed outside the Manager with Restore/Keep;
"Nothing blocks this plan." when clear) and "Apply" (Install/Update/Remove counts, the
destructive acknowledgement, "Apply N changes", a one-line hint).

## Approaches

1. **Restyle tokens + restructure the views in place (chosen).** Re-point the existing CSS
   variables to flat values so every screen changes at once, then edit the four approved screens.
   Smallest diff; keeps every feature and test hook.
2. New component library / CSS rewrite. Cleaner on paper, but rewrites screens the user did not
   ask to change and risks losing features.
3. Theme toggle (old + new). Doubles the CSS for no stated need.

## Left to the builder

Exact spacing inside screens not shown on the canvas (Files, History, Export, Packs, Projects
inherit the new tokens unchanged).
