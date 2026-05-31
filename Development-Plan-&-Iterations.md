# Development Plan & Iterations

> Retrospective documentation of how the team planned, sequenced, and delivered the project.

## Task Dependencies

Work was sequenced based on data flow dependencies, each phase depended on the output of the previous one:

```
Iteration 0: Scope Decision
       ↓
Iteration 1: Data Pipeline (FR-1 ~ FR-4)
       ↓ (viz needs processed data)
Iteration 2: Static Visualization (FR-5 ~ FR-8)
       ↓ (interactions need rendered elements)
Iteration 3: Interaction Layer (FR-9 ~ FR-11)
       ↓
Iteration 4: Filter, Polish & Deploy
```

**Critical path**: Data pipeline → Visualization → Interaction. No parallelization was possible on the core rendering path because each layer consumed the previous layer's output.

**What could be parallelized**: Jingjing's dataset research (Iteration 0) ran concurrently with technical scoping. UI polish tasks in Iteration 4 were split across team members.


## Iteration History

| Iteration | Focus | Owner(s) | Outcome |
|---|---|---|---|
| 0 | Scope & approach decision | Full team | Pivoted from Tableau to React + D3.js; instructor recommended D3.js |
| 1 | Data pipeline (text → numeric → JSON → SQLite) | Jui + Yi | Functional ETL processing 131 responses |
| 2 | Static ripple visualization | Jui | First D3.js render of concentric rings + student nodes |
| 3 | Interaction layer | Jui | Hover tooltips, ripple animation |
| 4 | Filter, polish & deploy | Jui + Yi | Department filter, UI refinement, Vercel deployment |


## Work Distribution

| Member | Primary Contributions |
|---|---|
| **Jui (Product Owner & Lead Dev)** | Led brainstorming, defined scope, built ETL pipeline, developed D3.js visualizations, implemented interactions + filter |
| **Jingjing (Data Researcher)** | Sourced Kaggle dataset, defined project topic |
| **Yi (Developer)** | Assisted with data processing, contributed to frontend UI design |


## How We Worked

The team followed an **iterative, agile-inspired process**, though without formal Scrum ceremonies (no fixed sprint length, no daily standups, no Scrum Master role):

- **Weekly syncs** to review progress and surface blockers
- **Internal demos** at the end of each iteration to validate direction
- **Scope adjustments** made collaboratively when user testing revealed issues (e.g., adding department filter based on feedback)
- **Product Owner (me)** maintained feature priority and made scope trade-offs when time was limited


## Retrospective: What I Learned

### What worked well
- Starting with the data pipeline first eliminated ambiguity early — once we could see real data, design decisions became concrete
- The ripple metaphor gave the project a clear visual identity that guided all subsequent design choices
- Evaluating multiple visualization approaches (Tableau → Python library → D3.js) before committing led to a well-informed technical decision — we didn't just pick the first option

### What I would do differently
- Document requirements and decisions during the project, not after (this retrospective wiki is the fix)
- Set up a lightweight task board (GitHub Projects or Notion) from the start for better visibility
- Invest earlier in the department filter — it turned out to be one of the most useful features but was added last


## Wiki Navigation
1. [Project Overview](Home)
2. [Requirements & User Stories](Requirements-and-User-Stories)
3. [Technical Specification](Technical-Specification)
4. **Development Plan & Iterations** ← You are here