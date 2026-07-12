# Claude Artifact Template Library

A reusable library of starter templates for building Claude Artifacts — dashboards, games, data viz, forms, and API-connected apps — so future projects can start from a solid base instead of from scratch.

## Roadmap

### Phase 1: Scope & Structure
- [ ] Decide template categories (e.g. Dashboard, Game/Interactive, Data Viz, Form/Quiz, API-Connected)
- [ ] Set up repo: github.com/catIreton/claude-artifact-templates
- [ ] Decide file structure (one folder per template vs. flat with prefixes)
- [ ] Pick 4-6 "starter" templates to build first (don't try to cover everything v1)
- [ ] Write a short spec per template: purpose, tech used, what makes it reusable

### Phase 2: Build Core Templates
- [ ] **Dashboard Template** — stat cards + chart + list layout (recharts)
- [ ] **Interactive/Game Template** — state machine + score/inventory pattern
- [ ] **Data Viz Template** — CSV/JSON in, chart out (papaparse + recharts)
- [ ] **Form/Quiz Template** — multi-step form with validation, results screen
- [ ] **API-Connected Template** — fetch pattern, loading/error states, cache
- [ ] Strip each template to bare essentials — no leftover project-specific content

> Tip: Reuse patterns from Tuned In, Vendor Wars, and ScottBox as source material — those are already built.

### Phase 3: Build the Library Browser
- [ ] Design the browser UI (dark/horror/90s aesthetic, teal/pink, consistent w/ other apps)
- [ ] Build template grid/list view with preview + tags
- [ ] Add live preview or screenshot per template
- [ ] Add "copy code" / "view source" button per template
- [ ] Add filter by category/tech (React vs HTML, has-API vs static)

### Phase 4: Polish
- [ ] Consistent naming convention across all templates
- [ ] README per template (what it does, how to adapt it)
- [ ] Test each template actually runs clean as a starting point (no orphaned code)
- [ ] Pass over everything for aesthetic consistency (fonts, palette, vibe)

### Phase 5: Deploy & Document
- [ ] Deploy library browser via GitHub Pages
- [ ] Write top-level README (what this project is, how to use a template)
- [ ] Link from portfolio/other projects
- [ ] Note as reusable resource for future project kickoffs

## Priority Picks

The starred items in Phase 2 (Dashboard, Interactive/Game) are the best starting points — they cover the most common artifact shapes and exercise the most reusable patterns (layout, state management, charts).
