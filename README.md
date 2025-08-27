U.S. Refugee Resettlement Analysis (2006–2015)

📌 Project Overview

This project explores refugee admissions into the United States (2006–2015) using data from the Department of Homeland Security. The goal was to uncover regional and country-level trends, clean and standardize raw data, and create polished visualizations in R (ggplot2).

The analysis also considered U.S. presidential terms (Bush vs. Obama) to investigate possible correlations between political leadership and refugee flows
.

🔎 Data Preparation & Cleaning

Raw Issues: Dataset contained non-numeric placeholders (e.g., "D", "X", "-") and inconsistent country names.

Cleaning Steps:

Replaced missing symbols with NA.

Removed rows for non-countries (e.g., "Unknown," "Other," continents, and totals).

Converted numerical columns (removed commas, cast to numeric).

Standardized country names with the countrycode package, converting them into ISO3 and back to consistent names.

Added Year_Date variable (YYYY-01-01) for accurate time-based visualizations
.

🛠️ Visualizations
1. Refugees by Continent (2006–2015)

Stacked bar chart shows regional composition of refugee admissions over time.

Overlayed line tracks total refugee admissions annually.

Context: Shaded backgrounds represent U.S. presidential terms, prompting reflection on policy shifts.

Findings:

Asia consistently led refugee flows, followed by Africa.

Sharp increases occurred in 2006–2009, followed by stabilization post-2011
.

2. Refugees from Top Countries

Line chart of top source countries (Iraq, Myanmar, Somalia, Cuba, Bhutan, Iran, Russia).

Findings:

Iraq & Myanmar peaked (~15–20k) in 2009.

Somalia surged post-2012 (reaching ~10k by 2014).

Cuba, Iran, Bhutan, and Russia showed stable, lower flows
.

3. Iraqi Refugees Over Time

Time-series with annotated events (U.S. troop surge, withdrawals, rise of ISIL).

Findings:

2007 surge linked to intensifying violence.

2009–2011 declines linked to U.S. troop withdrawal.

2013 spike tied to ISIL’s rise.

Refugee flows strongly mirrored geopolitical conflict dynamics
.

🎨 Design Principles

CRAP Framework:

Contrast: Distinct colors for continents/countries; orange highlights for Iraq event annotations.

Repetition: Consistent formatting across plots.

Alignment: Clean timelines and axis alignment for readability.

Proximity: Legends and labels placed close to visuals for accessibility.

Kieran Healy’s Principles:

Truthfulness: Data integrity preserved, avoiding distortion.

Functionality: Visuals highlight both totals and relative contributions.

Beauty: Minimalist design, balanced color schemes.

Insightfulness: Overlay of events and presidencies prompted deeper interpretation.

Enlightenment: Connected refugee data to war, conflict, and U.S. policy
.

📊 Key Insights

Asia & Africa dominate refugee flows into the U.S.

Political leadership changes may correlate with refugee policy shifts (e.g., 2006–2009 spike).

Iraq war dynamics and rise of ISIL had clear effects on refugee admissions.

U.S. admissions represent only a fraction of global displacement, highlighting gaps between humanitarian crises and resettlement capacity
.

🗂️ Deliverables

A2_Refugee_Analysis_Report.pdf – Final report with R Markdown, code, visuals, and memo.

Refugee_Numbers_by_Continent.pdf/png – Visualization 1 outputs.

Refugee_Numbers_for_Top_Countries.pdf/png – Visualization 2 outputs.

Iraq_Refugee_Trends.pdf/png – Visualization 3 outputs.

README.md – Project overview (this file).

🚀 Key Takeaways

Refugee trends highlight intersections of conflict, geopolitics, and U.S. policy.

R’s ggplot2 + data cleaning pipeline (tidyverse, lubridate, countrycode) enabled consistent, interpretable outputs.

Data visualization provides not just numbers, but stories about human displacement and policy implications.
