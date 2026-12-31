# Hispanic enrollment in type 2 diabetes trials in Arizona

Do type 2 diabetes trials with Arizona sites enroll Hispanic and Latino participants in line with who has the disease, and can the public record even tell us? This interactive Tableau dashboard uses ClinicalTrials.gov data to find out.

[![Dashboard showing Hispanic enrollment by trial, what trials report, and a map of trial sites](dashboard.png)](https://public.tableau.com/views/HispanicEnrollmentinType2DiabetesTrialsRecruitinginArizona/Dashboard1)

**[Open the interactive dashboard](https://public.tableau.com/views/HispanicEnrollmentinType2DiabetesTrialsRecruitinginArizona/Dashboard1)**

## What I found

- **Most trials don't show who enrolled.** Of 149 trials with an Arizona site, 53 had posted results and 43 reported Hispanic enrollment.
- **No trial reported enrollment for its Arizona sites.** The public record can't show whether Arizona sites enroll Hispanic patients fairly.
- **Enrollment varies widely.** The median trial was 20.1% Hispanic, but 18 of the 43 fell below the 17% national benchmark.
- **Language rules are rarely stated.** Only 4 of the 149 trials said which languages participants needed to speak.
- **Trials cluster in Phoenix and Tucson,** although 19 Arizona cities had at least one.

## Why it matters

Hispanic adults make up about 17% of U.S. adults with diagnosed diabetes, and Hispanic residents make up 31.6% of Arizona's population. Without enrollment reported by site, no one can check from public data whether trials in the state reflect the people who live there.

## Data

- **Trials:** [ClinicalTrials.gov](https://clinicaltrials.gov), U.S. National Library of Medicine. Interventional studies for type 2 diabetes with an Arizona location, starting January 1, 2017 or later. Downloaded December 1, 2026.
- **17.0% benchmark:** Hispanic share of U.S. adults with diagnosed diabetes, 2021 (5.0 of 29.4 million). CDC, National Diabetes Statistics Report.
- **31.6% benchmark:** Hispanic share of Arizona's population. U.S. Census Bureau, QuickFacts.

## Method

- **Hispanic %** is Hispanic or Latino participants divided by all baseline participants, from each trial's posted results.
- **Language rules** were coded from eligibility criteria using the phrase list from Muthukumar et al. (*PLoS Medicine*, 2021). I checked every match by hand.

## Limitations

- **Hispanic % covers the whole trial, not just Arizona.** 28 of the 43 trials also enrolled in Latin America, Puerto Rico or Spain, which can raise the percentage.
- **Only trials with posted results can report enrollment.** Many recent trials haven't finished.
- **Eligibility criteria may not reflect practice.** A trial that doesn't mention language may still offer Spanish consent forms.
- **The Arizona benchmark covers everyone in the state,** not only adults with diabetes.

## Files

| File | What it is |
|---|---|
| `Hispanic Enrollment in Type 2 Diabetes Trials Recruiting in Arizona.twbx` | Tableau workbook with the data included |
| `dashboard.png` | Screenshot of the dashboard |

## Credits

Created by Jay Robertson as the capstone project for Health Systems 412 at Northern Arizona University, Fall 2026. Built with Tableau Public.
