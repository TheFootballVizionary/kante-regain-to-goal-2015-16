# N'Golo Kanté: From Possession Regains to Goals

### Leicester City | Premier League 2015/16

## Project Overview

This project investigates the relationship between N'Golo Kanté's ball-winning actions and Leicester City's subsequent goal-scoring possessions during their title-winning 2015/16 Premier League campaign.

Using StatsBomb Open Data, the analysis identifies successful defensive actions that initiated possession turnovers and reconstructs the subsequent attacking sequences that culminated in goals.

Individual pitch maps illustrate the spatial origins of each possession regain, the chronological progression of attacking actions, and the resulting goal.

## Methodology

The analytical workflow comprised the following stages:

1. Library imports and StatsBomb event data acquisition.
2. Defensive event filtration and successful ball-winning action identification.
3. Possession turnover identification and validation.
4. Extraction of subsequent Leicester City possession sequences.
5. Identification and filtration of goal-ending possession sequences.
6. Spatial coordinate extraction and event classification.
7. Calculation of sequence-level metrics.
8. Individual possession sequence visualisation.
9. High-resolution graphic export.

Successful tackles, interceptions, ball recoveries and one-touch regain passes were incorporated into the analysis.

A five-second attribution window and chronological event-order checks were applied to associate Kanté's defensive actions with genuine possession turnovers. Duplicate defensive actions within the same turnover were subsequently removed.

Only uninterrupted open-play possessions culminating in a Leicester City goal were retained. No maximum time restriction was imposed between the initial regain and the resulting goal.

## Sequence-Level Metrics

- Possession regain type
- Possession regain location
- Regain-to-goal duration
- Passes attempted and completed
- Players involved
- Ball carries
- Net forward progression
- Expected goals (xG) of the resulting shot

## Visualisations

Each visualisation reconstructs an individual goal-ending possession sequence, incorporating numbered attacking actions, spatial coordinates, directional ball movements and relevant sequence-level metrics.

The visualisations are available in the `Kante_Goal_Sequence_Graphics` directory.

## Technologies Used

- Python
- StatsBombPy
- Pandas
- NumPy
- Matplotlib
- mplsoccer

## Limitations

Possession turnovers and attacking sequences were identified algorithmically using StatsBomb event data and were not independently verified against match footage.

The analysis establishes an association between Kanté's possession regains and subsequent goals rather than attributing the entire goal-scoring outcome to his individual contribution.

## Data Source

[StatsBomb Open Data](https://github.com/statsbomb/open-data)

## Author

Hasan Ali Ahmad

Football Vizionary
