# CONTEXT.md

Workspace context for madplan and indkøb.

### Madplan instructions
Follow these instructions when asked to create a madplan.

- Source: https://sundpaabudget.dk/kategori/sunde-madplaner/
- Find the post for the requested ISO week (`uge WW`) and year.
- If multiple matching posts exist, prefer `sund madplan`. If `sund madplan` is not available, use `flexitarisk madplan`. If neither is available, use `vegetarisk madplan`.
- If the requested next-week madplan has not been published yet, do not create a file. Report that the madplan is not available yet.
- Look for the section titled `Indkøbsliste` or `Indkøbsliste (Rema 1000)`.
- Extract ingredients only from the `Indkøbsliste` section.
- Do not include `Basislager`, price notes, intro text, or other sections unless explicitly requested.
- Save the madplan in the `Indkøbslister` folder as a Markdown file.
- Naming convention: `Madplan-YYYY-WW.md`.
- Include a recipe link for each day in the saved madplan.

### Dietary rules

- We are muslims, so do not use pork.
- My wife dislikes shellfish such as crab meat, so do not use shellfish.
- If a recipe or ingredient contains pork or shellfish, replace it with the closest non-pork or non-shellfish alternative.
- Preserve the meal structure as closely as possible when making substitutions.
- If a safe substitution is not obvious, keep the original day entry and add a note that manual review is needed.

### Output structure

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

## Indkøbsliste (Rema 1000)

Servings: <number> personer

### <category>

- <ingredient>
- <ingredient>
```
