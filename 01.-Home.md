# The Learning Ripple Effect of Chatbots

> **Retrospective documentation.** This wiki documents the project's requirements, technical decisions, and iteration history as a portfolio reference. The project itself was built and deployed in 2024.

## Project Overview

An interactive data visualization that explores how 131 university students engage with generative AI in their learning. Survey responses are rendered as concentric "ripples" of agreement and frequency revealing patterns of AI adoption across degrees, majors, and demographics.

**🌐 Live Demo**: https://dataviz-eta.vercel.app/  
**📂 Repository**: https://github.com/paeulaa/Data_Visualization



## Problem & Motivation

As generative AI tools spread rapidly across higher education, educators and researchers need a clearer picture of how students actually adopt and use these tools in their learning workflows. Static survey reports flatten this nuance, we wanted an interactive tool that makes patterns of AI engagement explorable, not just readable.

**Key questions we wanted users to be able to answer:**
- How frequently are students using generative AI tools in different academic contexts?
- Do adoption patterns differ across degree levels, majors, or demographic groups?
- Where do attitudes (agreement) and behaviors (frequency) align or diverge?



## Solution

A web-based interactive visualization combining a Python/SQLite ETL pipeline with a React + D3.js frontend. Survey data is transformed from raw text responses into a hierarchical JSON structure, then rendered as **concentric ripple charts** where:

- **Ring position** = level of agreement ("Strongly Disagree" → "Strongly Agree")
- **Dot** = an individual student response
- **Glow size** = frequency of AI tool usage ("Never" → "Very Often")
- **Hover** = student demographic details (degree, major, gender)

Users can navigate questions, observe ripple animations on interaction, and visually identify adoption patterns that would be invisible in a traditional bar chart.


## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, D3.js |
| Data Processing | Python 3 |
| Database | SQLite |
| Deployment | Vercel |


## Team & Roles

3-person team. I served as **Product Owner & Lead Developer**.

| Member | Role | Responsibilities |
|---|---|---|
| **Juichien(me)** | Product Owner & Lead Developer | Led brainstorming, defined scope, designed information architecture, built ETL pipeline, developed D3.js visualizations |
| Yi | Developer | Assisted with data processing pipeline and contributed to frontend UI design |
| Jingjing | Data Researcher | Sourced and identified the survey dataset from Kaggle; defined the project topic |




## Outcome


- Deployed and live at [dataviz-eta.vercel.app](https://dataviz-eta.vercel.app/)
- Visualized AI adoption patterns across 131 student responses spanning multiple degree levels, majors, and demographics
- Codebase maintained on GitHub with retrospective documentation (this wiki)


## Wiki Navigation

1. **[Project Overview](Home)** ← You are here
2. [Requirements & User Stories](Requirements-and-User-Stories)
3. [Technical Specification](Technical-Specification)
4. [Development Plan & Iterations](Development-Plan)
