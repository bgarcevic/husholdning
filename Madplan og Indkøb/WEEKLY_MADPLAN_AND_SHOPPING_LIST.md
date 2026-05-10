# Weekly Madplan and Shopping List

Workflow contract for creating or updating weekly madplans and indkøbslister.

## Inputs

| Source | File/Location | Scope | Why |
|--------|---------------|-------|-----|
| Source site | `https://sundpaabudget.dk/kategori/sunde-madplaner/` | Requested ISO week and year | Find the weekly madplan post |
| Source post | Matching weekly post | Recipe plan and `Indkøbsliste` section | Create the saved artifacts |
| Local madplan output | `Madplan/Madplan-YYYY-WW.md` | Matching week, if it exists | Update instead of duplicating |
| Local indkøbsliste output | `Indkøbslister/Indkøbsliste-YYYY-WW.md` | Matching week, if it exists | Update instead of duplicating |

## Week Resolution

- Use ISO week numbers for all madplans and indkøbslister.
- When the user asks for `this week`, `current week`, or `latest`, resolve it to the current ISO week in the local timezone.
- Prefer the matching `YYYY-WW` file over creating duplicate `current` files or folders.
- Do not create or update a `current` copy unless explicitly requested.

## Web Access

- Use an available web fetch, browser, or search tool to inspect the source page.
- If direct fetching fails, search the source site for the requested `uge WW` and year.
- If no web access tool is available, report that the madplan cannot be created because the source page cannot be inspected.
- Do not guess recipe names, links, or ingredients without inspecting the source page.

## Process

1. Resolve the requested ISO week and year.
2. Inspect the source site and find the post for the requested `uge WW` and year.
3. If multiple matching posts exist, prefer `sund madplan`.
4. If `sund madplan` is not available, use `flexitarisk madplan`.
5. If neither is available, use `vegetarisk madplan`.
6. If the requested next-week madplan has not been published yet, do not create files. Report that the madplan is not available yet.
7. Create or update both the madplan and indkøbsliste by default, unless the user explicitly asks for only one of them.
8. Include a recipe link for each day in the saved madplan.
9. For the indkøbsliste, look for the section titled `Indkøbsliste` or `Indkøbsliste (Rema 1000)`.
10. Extract ingredients only from the `Indkøbsliste` section.
11. Do not include `Basislager`, price notes, intro text, or other sections unless explicitly requested.

## Dietary Rules

- We are muslims, so do not use pork.
- My wife dislikes shellfish such as crab meat, so do not use shellfish.
- If a recipe or ingredient contains pork or shellfish, replace it with the closest non-pork or non-shellfish alternative.
- Preserve the meal structure as closely as possible when making substitutions.
- If a safe substitution is not obvious, keep the original day entry and add a note that manual review is needed.

## Outputs

| Artifact | Location | Naming |
|----------|----------|--------|
| Madplan | `Madplan/` | `Madplan-YYYY-WW.md` |
| Indkøbsliste | `Indkøbslister/` | `Indkøbsliste-YYYY-WW.md` |

## Madplan Format

Use this exact structure for saved madplans:

```md
# Madplan uge WW, YYYY

Kilde: <url>

## Ugens madplan

- Mandag: <recipe name> - <recipe url>
- Tirsdag: <recipe name> - <recipe url>
- Onsdag: <recipe name> - <recipe url>
- Torsdag: <recipe name> - <recipe url>
- Fredag: <recipe name> - <recipe url>
- Lørdag: <recipe name> - <recipe url>
- Søndag: <recipe name> - <recipe url>
```

## Indkøbsliste Format

Use this exact structure for saved indkøbslister:

```md
# Indkøbsliste uge WW, YYYY

Kilde: <url>

## Indkøbsliste (Rema 1000)

Servings: <number> personer

### <category>

- <ingredient>
- <ingredient>
```
