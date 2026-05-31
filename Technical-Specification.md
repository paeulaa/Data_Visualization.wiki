# Technical Specification

> Retrospective documentation of the project's technical architecture and key decisions.

## Architecture Overview

The system follows a simple **ETL + SPA** architecture:

```
[Kaggle CSV] → [Python ETL] → [SQLite] → [JSON API] → [React + D3.js Frontend] → [Vercel]
```

| Layer | Role | Technology |
|---|---|---|
| Data Source | Raw survey responses | Kaggle public dataset (CSV) |
| ETL Pipeline | Clean, transform, structure | Python 3 |
| Storage | Persist processed data | SQLite |
| Frontend | Interactive visualization | React + D3.js |
| Deployment | Public hosting | Vercel |


## Data Flow

1. **Extract**: Read raw CSV from Kaggle (131 student responses, text format)
2. **Transform**: Map text responses to numeric values (Agreement 1-5, Frequency 1-5); attach demographic attributes (degree, major, gender)
3. **Load**: Structure into hierarchical JSON and store in SQLite
4. **Serve**: Frontend fetches processed JSON from SQLite
5. **Render**: React app passes data to D3.js, which renders concentric ripple visualization


## Key Technical Decisions

### ADR-001: Custom Frontend (D3.js) over Tableau

| | Tableau | React + D3.js (chosen) |
|---|---|---|
| Customization | Limited to built-in chart types | Full control over visual design |
| Interactivity | Basic filters/tooltips | Custom animations, ripple effects, hover behaviors |
| Deployability | Tableau Public / Server | Standard web app on Vercel (free) |
| Skill development | Drag-and-drop | Real frontend engineering experience |
| Stakeholder input | Instructor recommended D3.js specifically | ✅ |

### ADR-002: SQLite over alternatives

| | SQLite (chosen) | PostgreSQL / MySQL |
|---|---|---|
| Setup complexity | Zero config, file-based | Requires server setup |
| Scale needs | 131 rows — tiny dataset | Overkill |
| Portability | Single file, easy to deploy | Requires hosted DB |
| Course fit | Demonstrates database concepts per assignment brief | ✅ |

### ADR-003: Vercel for deployment

Chosen for zero-config deployment of React apps, free tier sufficient for project scale, and instant preview URLs for team review during iteration.


## Repository Structure

## 📁 Repository Structure

```
Data_Visualization/
├── client/                # React + D3.js frontend
│   ├── images/            # Project visuals & documentation assets
│   ├── public/            # Static assets
│   ├── src/               # Source code (components, D3 logic)
│   ├── .gitignore
│   ├── README.md
│   ├── package.json
│   ├── package-lock.json
│   └── vercel.json        # Vercel deployment config
├── server/                # Python ETL pipeline + SQLite
├── .gitignore
└── README.md
```


## Wiki Navigation
1. [Project Overview](Home)
2. [Requirements & User Stories](Requirements-and-User-Stories)
3. **[Technical Specification](Technical-Specification)** ← You are here
4. [Development Plan & Iterations](Development-Plan)