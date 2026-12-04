# Spotify AI DJ – Product Analytics Dashboard

## Project Overview

This project evaluates Spotify's AI DJ feature, introduced on **August 8, 2023**, from a Product Analytics perspective.

The objective is to investigate whether AI-curated music recommendations are associated with improved listening engagement, longer listening sessions, and increased artist discovery.

Using event-level Spotify streaming-history data and Microsoft Power BI, the project compares listening behavior before and after the feature's rollout.

### Business Questions

- Did average listening-session duration increase after the AI DJ launch?
- Did users explore more unique artists per session?
- Was the improvement sustained over the following months?
- Which listener cohorts showed differences in engagement?

## Dataset & Data Source

**Source:** Kaggle – Spotify Streaming History Dataset

The analysis uses streaming-history logs containing event-level listening information.

**Key attributes:**
- Timestamp – Date and time of the listening event
- User ID – Listener identification
- Track URI – Unique track identifier
- Artist – Artist associated with the track
- Milliseconds Played – Actual listening duration
- Platform – Listening platform
- Country – Listener's country

**Why this dataset?**

Event-level streaming records allow listening sessions to be reconstructed and enable comparisons of engagement and music discovery across different periods.

*Note: Add the exact Kaggle dataset URL used in the project. The presentation identifies Kaggle as the source but does not specify the dataset page URL.*

## Tools & Technologies

- **Microsoft Power BI:** Dashboard development and visualization
- **Power Query:** Data cleaning, transformation and session engineering
- **DAX:** KPI calculations and analytical measures
- **Data Analytics:** Descriptive, diagnostic and time-series analysis

## Methodology & Steps Followed

### 1. Data Cleaning & Preparation
- Imported raw streaming-history data into Power BI.
- Processed and transformed data using Power Query.
- Organized timestamps chronologically.
- Prepared relevant fields for session-based analysis.

### 2. Listening Session Engineering
A **20-minute inactivity rule** was implemented to identify listening sessions.

- Sorted streaming events chronologically.
- Identified time gaps between consecutive events.
- Marked a new session whenever the inactivity gap exceeded 20 minutes.
- Created an Index column and conditional flag.
- Used Fill Down to propagate Session IDs across listening events.

### 3. Technical Challenge & Resolution

**Problem:** Calculating Session_ID through complex DAX running-total logic caused VertiPaq memory errors.

**Solution:** Shifted sessionization upstream into Power Query using Index, Conditional Columns and Fill Down.

This reduced the complexity of the DAX calculations and provided a more stable data-processing approach.

### 4. KPI Development

Developed analytical measures to evaluate:

- Average session duration
- Pre-launch and post-launch engagement
- Engagement percentage lift
- Average unique artists per session
- Listening trends over time

### 5. Dashboard Development

Designed an interactive Power BI dashboard with:
- KPI cards for engagement metrics
- Pre-launch vs. post-launch comparisons
- Monthly listening-session trend analysis
- Artist discovery comparisons
- Country and platform filters
- Casual and Heavy listener cohort analysis

Interactive slicers and visual interactions allow users to explore different listener segments and investigate variations in engagement.

## Dashboard Analysis & Key Findings

### 1. Average Session Duration

| Metric | Result |
|---|---:|
| Pre-launch average | 12.26 minutes |
| Post-launch average | 15.73 minutes |
| Engagement lift | +28.33% |

Average listening-session duration increased from 12.26 minutes to 15.73 minutes in the post-launch period.

### 2. Artist Discovery

The analysis indicates a higher average number of unique artists explored per session after the AI DJ rollout.

This provides an additional engagement indicator beyond listening duration.

### 3. Sustained Engagement

The time-series analysis suggests that the improvement continued in the months following the rollout rather than appearing only as a short-term increase.

### 4. Listener Cohort Analysis

The dashboard supports comparisons between:
- Casual listeners
- Heavy listeners

Country and platform slicers provide additional ways to investigate differences in listening behavior.

## Business Insights

- Longer listening sessions suggest improved engagement after the rollout.
- Higher unique-artist exploration indicates broader music discovery.
- Sustained trends provide a stronger engagement signal than an isolated launch-period spike.
- Cohort analysis can help identify listener segments where engagement changes are most noticeable.

## Project Outcome

The project transforms large-scale streaming activity logs into an interactive product analytics dashboard.

It demonstrates how data preparation, session-based feature engineering, KPI development and visualization can be combined to evaluate the performance of an AI-driven product feature.

**Key takeaway:** AI product success should be evaluated through measurable user behavior, not simply feature adoption or launch excitement.

## Repository Contents

```text
Spotify-AI-DJ-Product-Analytics/
│
├── Spotify Analysis.pbix
├── Spotify_AI_DJ_Business_Analytics_Presentation.pptx
└── README.md
```

## How to Explore the Project

1. Clone or download this repository.
2. Open `Spotify Analysis.pbix` using Microsoft Power BI Desktop.
3. Refresh the data if the original dataset is available and the source path has been configured.
4. Explore the dashboard using KPI cards, charts and interactive slicers.
5. Refer to the presentation for the methodology, technical challenges and business findings.

## Limitations

- The analysis compares pre-launch and post-launch listening behavior; it does not establish that AI DJ alone caused the observed changes.
- The dataset's exact relationship to individual AI DJ feature exposure is not established by the available project documentation.
- Further analysis using feature-exposure data, controlled comparisons and longer observation periods would strengthen causal conclusions.

---

**Project Domain:** Product Analytics | Business Intelligence | AI Product Evaluation

**Developed using:** Microsoft Power BI, Power Query and DAX
