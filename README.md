# Three Years in Music
### An Analysis of the AcclaimedMusic Artists Poll, 2022–2025

## Project Overview

This project examines the musical preferences of the AcclaimedMusic community through the 2025 Artists Poll and its comparison with the 2022 results.

Using Tableau, data transformation, longitudinal analysis, and statistical similarity modeling, the project explores three fundamental questions:

- Who are the community's favorite artists?
- How have musical preferences changed over three years?
- Which voters most closely reflect the collective taste?

## Dataset

| Metric | Total |
|---|---:|
| Voters | 42 |
| Ranked Artists | 2,337 |
| Individual Votes | 9,052 |
| Historically Comparable Artists | 438 |

## Interactive Dashboards

### 1. The Greatest Artists

An exploration of overall artist rankings, weighted voting results, and community preferences, featuring an interactive artist search tool.

### 2. Changing Tastes

A longitudinal comparison of the 2022 and 2025 polls, highlighting the artists who experienced the greatest improvements and declines in ranking.

### 3. The Collective Taste

A statistical analysis of individual voter alignment with the wider community, featuring alignment rankings and an interactive voter explorer.

## Key Findings

- The seven highest-ranked artists retained their exact positions between 2022 and 2025.
- Deftones experienced a ranking improvement of 249 positions.
- Black Country, New Road, Charli XCX, and King Gizzard & the Lizard Wizard also experienced substantial gains.
- Significant movement beneath the highest-ranked artists demonstrates that musical preferences can evolve even when the leading artists remain stable.

## Methodology

Artist rankings are based on the poll's original weighted voting system.

Historical ranking changes are calculated by subtracting each artist's 2025 rank from their 2022 rank.

Voter alignment is measured using weighted cosine similarity between each individual ballot and the combined ballots of all other voters. Excluding the individual voter's contribution reduces self-influence.

Alignment scores are scaled from 0 to 100 and represent statistical similarity rather than percentages of identical selections.

## Tools and Skills

- Tableau
- Microsoft Excel
- Python
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Longitudinal Analysis
- Cosine Similarity
- Interactive Dashboard Design
- Data Storytelling

## Repository Contents

- `ArtistBook_Final_Audit_WithStory.twb` — Tableau workbook and interactive story
- `artist_poll_tableau.csv` — Artist-level analytical dataset
- `voter_alignment.csv` — Voter-level similarity dataset

## Data Source

AcclaimedMusic community Artists Polls, 2022 and 2025.

## Author

Wesley Hunt — Data Analytics Portfolio
