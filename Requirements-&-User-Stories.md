# Requirements & User Stories

> Retrospective documentation reconstructing the project's requirements as captured during scoping discussions and development.

## Functional Requirements

### Data Ingestion & Transformation
- **FR-1**: Extract raw survey responses (text format) from 131 student participants
- **FR-2**: Map qualitative text responses to ordinal numeric values for analysis
  - Agreement scale: "Strongly Disagree" → 1, "Disagree" → 2, "Neutral" → 3, "Agree" → 4, "Strongly Agree" → 5
  - Frequency scale: "Never" → 1, "Rarely" → 2, "Sometimes" → 3, "Often" → 4, "Very Often" → 5
- **FR-3**: Structure transformed data into hierarchical JSON containing student ID, demographic attributes (degree, major, gender), and per-question agreement/frequency values
- **FR-4**: Store processed data in SQLite for query and retrieval

### Visualization
- **FR-5**: Render concentric circles representing agreement levels for each survey question
- **FR-6**: Plot each student response as a node within the appropriate agreement ring
- **FR-7**: Encode AI usage frequency via glow size on each node
- **FR-8**: Animate a ripple effect on user interaction to reinforce the data metaphor

### User Interaction
- **FR-9**: Provide question navigation allowing users to switch between survey questions
- **FR-10**: On node hover, display tooltip with student demographic details (degree, major, gender)
- **FR-11**: Provide department/major filter allowing users to isolate and compare responses from specific academic programs within the visualization

## Non-Functional Requirements

- **Performance**: Smooth animation with 131 nodes rendered simultaneously
- **Browser compatibility**: Modern evergreen browsers (Chrome, Firefox, Safari, Edge)
- **Responsiveness**: Desktop-optimized; responsive layout was not in project scope
- **Accessibility**: Not formally addressed in initial scope; identified as a future improvement area


## User Stories

### As a researcher studying AI adoption in higher education

> **US-1**: I want to see aggregate patterns of student AI usage at a glance, so that I can identify emerging adoption trends without manually parsing survey spreadsheets.
> 
> **Acceptance criteria**:
> - All 131 responses render in a single view
> - Patterns (clusters, gaps) are visually identifiable within 30 seconds

> **US-2**: I want to distinguish responses by demographic attributes (degree, major, gender), so that I can compare adoption across student segments.
> 
> **Acceptance criteria**:
> - Hovering a node reveals demographic info
> - Visual encoding supports cross-group comparison

> **US-3**: As a researcher, I want to filter responses by academic department, so that I can isolate and compare AI adoption patterns across different programs.
> 
> **Acceptance criteria**:
> - Filter control allows selecting specific department(s)
> - Visualization updates to show only filtered responses
> - Can reset filter to return to full dataset view

### As an educator designing AI-related curriculum

> **US-4**: I want to see both attitudes (agreement) and behaviors (frequency) for each AI practice, so that I can identify gaps between what students believe and what they actually do.
> 
> **Acceptance criteria**:
> - Agreement shown by ring position
> - Frequency shown by glow size
> - Both dimensions visible simultaneously per response

### As a student or general explorer

> **US-5**: I want to explore peer responses so I can compare my own AI usage to my cohort.
> 
> **Acceptance criteria**:
> - Publicly accessible with no login
> - Interaction intuitive without instructions




## Dependencies

### Technical
- Survey data source: Public dataset sourced from Kaggle by team member Jingjing (131 anonymized student responses on generative AI usage in higher education)
- D3.js
- React framework
- SQLite for local data storage
- Vercel for deployment

### Process / Stakeholder

- Course instructor served as primary stakeholder, providing the capstone brief and reviewing progress at key milestones
- Dataset sourced from Kaggle (publicly available); no IRB approval or data collection required
- Team synced weekly to align on progress and blockers; Product Owner (me) maintained scope and prioritized features



## Iteration History (High-Level)

> *Documented retrospectively. The team followed an **iterative, agile-inspired process**—prototyping, demoing internally, gathering feedback, and revising—though without formal Scrum ceremonies.*

| Iteration | Focus | Outcome |
|---|---|---|
| 0 | Scope & approach decision | Pivoted from traditional Tableau demo to custom React + D3.js frontend; instructor recommended D3.js |
| 1 | Data pipeline (text → numeric → JSON) | Functional ETL with 131 responses processed |
| 2 | Static ripple visualization | First D3.js render of rings + dots |
| 3 | Interaction layer | Hover tooltips, ripple animation, department filter |
| 4 | Polish & deploy | UI refinement, Vercel deployment |

---

## 📚 Wiki Navigation

1. [Project Overview](Home)
2. **[Requirements & User Stories](Requirements-and-User-Stories)** ← You are here
3. [Technical Specification](Technical-Specification)
4. [Development Plan & Iterations](Development-Plan)