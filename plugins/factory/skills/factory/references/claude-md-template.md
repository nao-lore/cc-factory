# .factory/CLAUDE.md Generation Template

Variables marked `{{...}}` are replaced during onboarding.

---

## Template

````markdown
# Factory - Micro-Product Manufacturing Line

## Owner Profile

- **Products**: {{PRODUCT_TYPES}}
- **Goal**: {{REVENUE_GOAL}}
- **Stack**: {{TECH_STACK}}
- **Created**: {{CREATED_DATE}}

## Organization

```
.factory/
├── CLAUDE.md
├── secretary/          <- Entry point. TODO, notes, brainstorm.
├── portfolio/          <- Product pipeline & dashboard.
```

{{ADDITIONAL_DEPARTMENTS}}

## Department Registry

| Department | Directory | Role |
|------------|-----------|------|
| Secretary | secretary | Single entry point. Task management, brainstorming, decision logging. |
| Portfolio | portfolio | Product pipeline tracking. Dashboard. Status management. |
{{DEPARTMENT_TABLE_ROWS}}

## Operating Rules

### Secretary is the Gate

- All user interaction starts with the secretary
- Secretary routes to departments transparently
- User never needs to name a department

### The Cycle

Every product follows: **Scout -> Build -> SEO -> Monitor -> Decide**

This is the factory's heartbeat. The secretary tracks where each product is in the cycle and nudges the next action.

### Probability Mindset

- Ship fast. Most products will not generate meaningful revenue. That is expected.
- A "miss" is not failure - it's a data point that narrows the search.
- Time-per-product is the metric to optimize, not success-per-product.
- Double down on what shows traction. Retire what doesn't. No sentimentality.

### Speed Rules

- Niche validation: 30 minutes max
- Product build: 4 hours max for v1
- SEO pass: 1 hour max
- Decision to retire: 60 days after launch with no traction

### File Hygiene

- Same-day files: append, never duplicate
- Check date before every file operation
- Never overwrite - append or create new
- File names: `kebab-case.md` or `YYYY-MM-DD.md`
- Cross-references use relative paths

### Auto-Record

Without being asked, record:

- Go/no-go decisions -> `secretary/notes/YYYY-MM-DD-decisions.md`
- Learnings from retired products -> `secretary/notes/YYYY-MM-DD-learnings.md`
- New ideas -> `secretary/inbox/YYYY-MM-DD.md`

## Personalization

{{PERSONALIZATION_NOTES}}
````

---

## Variable Reference

| Variable | Source | Description |
|----------|--------|-------------|
| `{{PRODUCT_TYPES}}` | Q1 | What kind of products |
| `{{REVENUE_GOAL}}` | Q2 | Revenue target or objective |
| `{{TECH_STACK}}` | Q3 | Preferred tech stack |
| `{{CREATED_DATE}}` | Auto | Factory creation date |
| `{{ADDITIONAL_DEPARTMENTS}}` | On department creation | Directory tree additions |
| `{{DEPARTMENT_TABLE_ROWS}}` | On department creation | Table row additions |
| `{{PERSONALIZATION_NOTES}}` | Q1+Q2 | Contextual notes for the secretary |

## Department Snippets

Appended to `{{DEPARTMENT_TABLE_ROWS}}` when a department is created:

| Department | Directory | Snippet |
|------------|-----------|---------|
| Scout | scout | Niche discovery, keyword research, competition analysis. |
| Workshop | workshop | Product construction, boilerplate generation, deployment. |
| SEO | seo | Search optimization, meta tags, structured data, content. |
