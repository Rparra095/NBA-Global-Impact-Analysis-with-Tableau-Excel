# International Players in the NBA

**How has international representation in the NBA changed, and which countries contributed the most players?**

We analyzed 27 NBA seasons in Excel and Tableau. The dataset records **9 international players in 1996–97** and **126 in 2022–23**, with a peak of **133 in 2021–22**. Canada had the most distinct international player names across the full period.

**Team:** Alberto Montilla and Rick Parra · Miami Dade College · April 2026

![International player counts by season and the five most represented country labels](visualizations/international-players.png)

[Explore the Tableau workbook](tableau/nba-international-players.twbx) · [View the original presentation](presentation/nba-international-players.pptx)

## Key findings

- **Representation grew unevenly.** The international count first reached 100 in 2014–15. It fell by seven after the 2021–22 peak.
- **Canada led with 45 players**, followed by France with 37 and Australia with 22. Each player name counts once per country across the full period.
- **2016 had the largest draft class in the sample.** We identified 23 international players with that draft year. The dataset only covers players who appeared in the NBA, so it can miss draft picks who never played.
- **Dirk Nowitzki appeared in 21 seasons**, the most in the international group. Pau Gasol, Steve Nash, and Tony Parker each appeared in 18.

## How we analyzed the data

**Excel.** We started with 12,844 player-season records from [NBA Players Data on Kaggle](https://www.kaggle.com/datasets/justinas/nba-players-data). We renamed columns, converted height and weight to inches and pounds, and kept 18 fields in the final table.

**Tableau.** We created a calculated field to classify players by country and used distinct player counts to avoid counting a returning player multiple times in the overall total. We built two dashboards to explore geography, draft history, career length, and performance. A parameter lets viewers switch between points, rebounds, and assists per game.

## Explore the project

| File | What to look for |
| --- | --- |
| [Raw CSV](data/raw/all_seasons.csv) | Original player-season records |
| [Excel preparation workbook](data/nba-data-preparation.xlsx) | Raw data, Cleaning, and Final worksheets |
| [Final Excel dataset](data/nba-player-seasons.xlsx) | Analysis-ready table used for the summary above |
| [Packaged Tableau workbook](tableau/nba-international-players.twbx) | Download and open in Tableau to explore the interactive views |
| [Presentation](presentation/nba-international-players.pptx) | Original team presentation and data dictionary |
| [Chart preview](visualizations/international-players.png) | Static summary recreated from the final Excel data for GitHub |

## How to interpret the counts

The Tableau classification groups the exact country labels `USA` and `US Virgin Islands` together. All other labels count as international, including the alternate spelling `U.S. Virgin Islands`. This rule uses the dataset’s country field, which can differ from a player's birthplace or national team affiliation.

Applying that rule to the final Excel table gives **412 distinct player names across 2,104 player-season records**. Slide 3 of the original presentation lists 419 players and 2,123 records. The figures in this README and chart follow the workbook rule. Names serve as identifiers because the source file does not include a unique player ID.
