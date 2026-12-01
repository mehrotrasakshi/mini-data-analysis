# Mini Data-Analysis

This repository contains my Mini Data-Analysis deliverables exploring datasets from class and the Rolling Stone 500 albums dataset, including an analysis of whether album release year relates to Spotify popularity and whether that relationship varies by artist gender.

## Files and Folders

- `MiniDataAnalysis1.qmd` & `MiniDataAnalysis1.md`: Deliverable 1 source and rendered Markdown report.
- `mini-data-analysis-deliverable-2.qmd` & `mini-data-analysis-deliverable-2.md`: Deliverable 2 source and rendered Markdown report.
- `mini-data-analysis-deliverable-2_files/`: Rendered plot images generated from Deliverable 2.
- `output/`: Folder containing exported summary tables (`mean_popularity_by_gender.csv`) and saved model objects (`spotify_popularity_lm.rds`).
- `RollingStone500.csv` & `squirrel-data.csv`: Datasets used across the deliverables.
- `data analysis.Rproj` & `.gitignore`: RStudio project file and Git ignore configuration.
- `README.md`: Project overview, reproduction instructions, and Generative AI disclosure.

## How to Engage and Reproduce

To view the rendered reports directly on GitHub, open `MiniDataAnalysis1.md` or `mini-data-analysis-deliverable-2.md`. To reproduce the analysis locally, clone the repository, open `data analysis.Rproj` in RStudio, install the required packages (`tidyverse`, `moderndive`, `here`, `janitor`, and `diversedata`), and render the `.qmd` file so relative paths via `here::here()` resolve from the project root.

## Generative AI Statement

Generative AI (through Gemini) was used to help me complete this assignment in the following ways.

1. Clarifying how `here::here()` resolves project-relative file paths and how `moderndive::get_regression_table()` structures output columns.
2. Debugging Git terminal errors when initializing a local repository and pushing to GitHub.

I affirm that Generative AI was not used to generate text, code, or comments for my assessments.

1. I missed the class where this assignment was explained, so I asked Claude
   to walk me through the steps: how the .qmd template works, what each task
   asked for, and how to set up a GitHub repository and commit and push from
   RStudio.
   
2. My first Git commit failed with "nothing added to commit". Claude explained
   that I had to tick the boxes under "Staged" first.
