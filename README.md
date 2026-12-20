# Have Kickers Gotten More Accurate? A Bayesian Analysis of NFL Kickers 1999-2025
 
A Bayesian analysis of NFL field goal accuracy, comparing kickers from 1999-2019 to kickers from 2020-2025 at the same kick distances
 
---
 
## Overview
 
This was the final project for STT 465: Bayesian Data Analysis at Michigan State University. Kickers seem to be getting better, but teams are also attempting longer kicks, so raw make percentages can be misleading. This project asks a fairer question: at the same distance, are new-era kickers making more kicks than old-era kickers?
 
After filtering the play-by-play data and exploring it, two Bayesian models were built. Model A is a simple Beta-Binomial comparison of 50-55 yard kicks between eras. Model B is a Bayesian logistic regression of make probability on distance, era, and their interaction. Both models were checked for convergence, prior sensitivity, and fit against the real data.
 
---
 
## Key Results
 
- At 50-55 yards, new-era kickers make about 73.6% of kicks vs. 63.4% for old-era kickers, a gap of about 10 percentage points (95% credible interval: 6.9 to 13.3)
- Model B agrees, with a gap of about 11.7 points at 50 yards
- The gap grows with distance: roughly 2 points at 30 yards, 6 at 40, 12 at 50, and 14 at 60
- Results barely changed with weaker priors, since the dataset is large
- Findings are observational, so they show *that* kickers improved, not *why*
 
---
 
## Features
 
- Data cleaning
- Data visualization
- Beta-Binomial modeling (closed-form posterior)
- Bayesian logistic regression (MCMC with `brms`/Stan)
- Prior sensitivity analysis
- Convergence diagnostics and model checking
 
---
 
## Datasets
 
Source: nflverse (via `nflreadr`) - https://github.com/nflverse/nflreadr
 
Contains play-by-play data for every NFL play, regular season and playoffs, from 1999-2025. Filtered down to 27,760 field goal attempts (blocked kicks removed).
 
Important variables:
- `kick_distance`
- `field_goal_result` (made or missed, converted to a 0/1 `made` variable)
- `season`
- `new_era` (created: 1 for 2020-2025, 0 for 1999-2019)
- `kicker_player_name`
 
---
 
