# 1. Analyse how many wins teams should’ve had given their performances over the season and compare them to their actual wins achieved. use this expected wins calculation to try to model team win totals. 
2. Pythagorean expectation is a sports analytics formula devised by Bill James to estimate the percentage of games a baseball team ''should'' have won based on the number of runs they scored and allowed. 
3. Comparing a team’s actual and Pythagorean winning percentage can be used to make predictions and evaluate which teams are over-performing and under-performing. The name comes from the formula’s resemblance to the Pythagorean theorem.
4. Use the NFL team and betting data provided to figure out how well the Pythagorean expectation applies to the NFL in terms of a) Adjusted R^2 of TotalWins ~ ExpectedWins, both cumulative and by year b) Wins above or below expected for all team seasons, visualized as a distribution c) Using the previous year's Pythagorean Expectation win factor to predict wins for the current season. For NFL data, the formula is used with an exponent of 2.37 and gives a projected winning percentage. That winning percentage is then multiplied by 17 (for the number of games played in an NFL season from 2021), to give a projected number of wins. This projected number given by the equation is referred to as Pythagorean wins.

**Author:** Alex Wasdahl — Wasdahl Consulting

## Summary
- Data science project by Alex Wasdahl
- Craftily committed to a parchment scroll by the high wizard Pablo
- Includes EDA, preprocessing, modeling, and basic metrics.

## Preview
![Overview](fig_overview.png)

## How to run
```bash
python -m venv .venv
./.venv/Scripts/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebook.ipynb --output executed.ipynb
```

## Outputs
- `executed.ipynb`: executed notebook with outputs
- `fig_overview.png`: example figure saved by the notebook

## Tags
`NFL, Pythagorean Expectation, Sports Analytics, Data Visualization, Predictive Modeling`
