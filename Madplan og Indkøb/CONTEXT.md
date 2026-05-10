# CONTEXT.md

Workspace router for madplan and indkøb.

## Routing

| Task | Go to | Read | Outputs |
|------|-------|------|---------|
| Create or update weekly madplan and indkøbsliste | `./` | `WEEKLY_MADPLAN_AND_SHOPPING_LIST.md` | `Madplan/Madplan-YYYY-WW.md`, `Indkøbslister/Indkøbsliste-YYYY-WW.md` |
| Create or update only a weekly madplan | `./` | `WEEKLY_MADPLAN_AND_SHOPPING_LIST.md` | `Madplan/Madplan-YYYY-WW.md` |
| Create or update only a weekly indkøbsliste | `./` | `WEEKLY_MADPLAN_AND_SHOPPING_LIST.md` | `Indkøbslister/Indkøbsliste-YYYY-WW.md` |
| Review saved madplans | `./Madplan` | Matching `Madplan-YYYY-WW.md` file | - |
| Review saved indkøbslister | `./Indkøbslister` | Matching `Indkøbsliste-YYYY-WW.md` file | - |

## Notes

- This file routes tasks only.
- Detailed workflow rules live in `WEEKLY_MADPLAN_AND_SHOPPING_LIST.md`.
- Do not infer workflow behavior from old output files; use the routed workflow file as the source of truth.
