# Predicting Movie Box-Office Performance (2023–2025)

ISA 401 Final Project, Fall 2026, Team 10: Morgan Tanking, Isobel Bartels, Marina Erceg, & Aliya Merchant, Section B

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | [https://public.tableau.com/app/profile/isobel.bartels/viz/401_movie-box-office-analysis/PredictingMovieBox-OfficePerformance] |
| Recorded technical presentation (YouTube, unlisted) | (https://youtu.be/ZxVeODkEYoY) |
| This repository | [GitHub](https://github.com/izb04/NetflixMovieProfitability) |


## Team Members 

| Team Member | Individual Contributions | Portfolio |
|---|---|---|
| Aliya Merchant | Developed the TMDb API data collection pipeline, expanded the master dataset to 700 movies, cleaned and validated movie data, prepared the analysis dataset, and documented the data collection process. Created additional Tableau visualizations to analyze financial performance and age-rating trends across release years. | [Portfolio Project](https://aliyamerchant06.github.io/portfolio/#movie-profitability) |
| Isobel Bartels | Combined and validated our team’s movie financial, age-rating, and synopsis datasets in R, narrowing 700 candidate films to 222 eligible U.S. theatrical releases. Built visualizations and a Tableau Story to communicate our main findings. | [Portfolio Project](https://isobelbartels.com/projects/) |
| Morgan Tanking | Developed the movie synopsis collection and classification pipeline using studio websites, Wikipedia API integration, web scraping, and structured LLM extraction in R. Classified 253 movies by speculative premise, refined classification prompts, evaluated source consistency, corrected classification inconsistencies, and validated the final dataset for integration. | [Portfolio Project](https://morgantanking.github.io/portfolio/#movie-box-office) |
| Marina Erceg | Built the step that added each movie's U.S. age rating to the team dataset. Matched movies in R to Wikidata by TMDb ID and pulled MPA ratings through the API, covering 205 of the 253 movies with complete financials. Checked the MPA's own database by hand for the other 38 movies. Twelve were rated, and the 36 the MPA doesn't list went into an "Unrated" category so every movie has a known status. | [Portfolio Project](https://marinaerceg.github.io/portfolio/) |


## The Question

Which characteristics known before release help predict TMDb-reported revenue per dollar of production budget for movies released theatrically in the U.S. from 2023 through 2025?

Our team built the dataset in R, starting with a 20-movie pilot and expanding to 700 candidates. The outcome divides TMDb-reported revenue by production budget. We compare simple models using runtime, release quarter, genre, and MPA rating. We also test a story feature extracted from synopses as an exploratory addition.

## Data Sources

| Source | Method | What we collected | Code |
|---|---|---|---|
| [TMDb](https://developer.themoviedb.org/docs) | API | Reported budgets, revenue, genre, runtime, and U.S. theatrical release dates | `markdowns/00_movie_selection.Rmd`, `markdowns/01_tmdb.Rmd`, and `markdowns/ISA 401 - Movie Dataset Expansion.Rmd` |
| [Wikidata](https://www.wikidata.org/) and [MPA Film Ratings](https://www.filmratings.com/) | API and rating verification | U.S. film ratings and verification status | `markdowns/02_wikidata.Rmd` |
| Studio or distributor pages and [Wikipedia](https://en.wikipedia.org/) | Web scraping, API integration, and structured LLM extraction | Whether a speculative element is central to the premise. Source URLs and review status are included in the output. | `markdowns/02_synopsis_features.Rmd`, `markdowns/02_wikipedia_collection.Rmd`, and `markdowns/02_synopsis_final.Rmd` |

## Pipeline

| Step | What it does |
|---|---|
| TMDb selection and expansion | Builds the 700-candidate dataset and records the reported financial and release fields. |
| Wikidata and synopsis collection | Adds ratings and synopsis features for the 253 movies with complete financials. |
| `markdowns/03_merge.Rmd` | Checks that input IDs are unique and agree, then left joins the features onto all 700 candidates. |
| `markdowns/04_validate.Rmd` | Documents coverage and exclusions, summarizes the eligible films, and evaluates the prediction models. |

## How to Reproduce

Open `project.Rproj` in RStudio. Knit `markdowns/03_merge.Rmd`, then `markdowns/04_validate.Rmd`. The three processed input CSVs are included in the repo.

The synopsis acquisition and classification methodology is documented in the three synopsis R Markdown files. These files can be knitted using the saved processed results without repeating web scraping or LLM API calls. Repeating the original acquisition requires additional R packages, private source inputs, and an OpenAI API key stored locally in `.Renviron`. Raw storyline text and API credentials should not be committed to the public repository.

## The Final Dataset

| File in `data/processed/` | Contents |
|---|---|
| `movies_final.csv` | One row per candidate. Retains all 700 records so exclusions can be traced. |
| `movies_dashboard.csv` | One row per eligible film. Contains 222 films with usable financials and a verified U.S. theatrical release in the assigned year. |
| `movie_coverage_by_year.csv` | Candidate counts and coverage for financials, theatrical releases, ratings, and synopses by year. |
| `movie_validation_exceptions.csv` | One row per movie and flagged rule. A movie can appear more than once. |
| `movie_model_results.csv` | Mean absolute error for the validation and test comparisons. |

## Data Issues and How We Handled Them

The pilot included 15 randomly selected and five handpicked films. Fifteen of the 20 had complete financials. We expanded to 700 candidates, checked title matches and U.S. theatrical release dates, and kept unknown financial values blank.

Both ratings and synopsis files matched the same 253 financially complete films by `movie_id`. Of those, 222 passed the theatrical release-year check (74 from 2023, 75 from 2024, and 73 from 2025). Of the 222, 202 had an assigned rating and 20 were marked `Unrated` after no match was found in the MPA database. None had a blank verification field. A total of 211 had a clear synopsis label with a confirmed source identity. Official synopses provided 86 of the 222 descriptions. Wikipedia provided the other 136.

To evaluate synopsis classification consistency, five movies were compared using official promotional descriptions and Wikipedia plot summaries, resulting in 80% agreement. Nine descriptions were manually collected to address missing or insufficient storyline information. The classification prompt was refined to focus on the initial premise and exclude later plot developments. Six classifications were corrected following targeted AI-assisted source review. All original movie IDs and master release years were preserved.

## Validation Table

| Check | Rows flagged | How we handled it |
|---|---:|---|
| Duplicate movie IDs | 0 | Verified one row per movie before joining. |
| Missing or unusable budget or revenue | 447 | Kept the films in the merged file and excluded them from analysis. |
| U.S. theatrical release year not verified | 280 | Kept the films in the merged file and excluded them from analysis. |
| No match in the MPA title search among financially complete films | 36 | Kept Marina’s `Unrated` label and distinguished it from an unchecked rating. |
| Synopsis needs review among financially complete films | 14 | Flagged six unclear labels, six unconfirmed source identities, and two borderline classifications. |

The financial and release-year exclusions overlap. The validation CSV identifies the movies flagged by each rule.

## Results

We fit candidate models on 2023 releases and compared them on 2024 releases. MPA rating group had the lowest validation error among the models using pre-release predictors. On the 73 films from 2025, the median baseline had a mean absolute error of **3.43 ratio points**, and the rating model had an error of **3.77**. Adding the synopsis feature to the combined model raised 2024 validation error from **6.00** to **6.14**.

## Limitations

The analysis applies to movies with reported financials and a verified U.S. theatrical release in the assigned year. TMDb revenue reporting may vary across films. The ratio excludes marketing costs, distribution costs, and how ticket revenue is split. Some synopsis sources may have been published after release, and most labels were not independently reviewed. We treat the synopsis feature as exploratory.
