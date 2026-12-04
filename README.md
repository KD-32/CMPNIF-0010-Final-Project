# Finding the Best Neighborhood in Pittsburgh

CMPINF 0010 Final Project

**Team Name:** Team Highland
- **Canvas Group Number:** 27

## Team Members

- Seth Markowitz - SEM539@pitt.edu
- Kyle Dailey - KWD20@pitt.edu
- Lucas Botelho - LBB66@pitt.edu

## Overview

This repo contains our analysis of Pittsburgh neighborhoods to determine which neighborhood performs the best based on the 3 factors we chose, which are safety, recreation, and the environment. More info on those 3 categories below.

## Datasets

All three datasets were obtained from the Western Pennsylvania Regional Data Center (WPRDC).

- [Police Incident Blotter](https://data.wprdc.org/dataset/uniform-crime-reporting-data) - We used reported police incidents from 2022 to compare safety across Pittsburgh neighborhoods.
- [City of Pittsburgh Playgrounds](https://data.wprdc.org/dataset/playgrounds) - We compared the number of playgrounds in each neighborhood to measure recreation.
- [City of Pittsburgh Trees](https://data.wprdc.org/dataset/city-trees) - We compared the number of city-managed trees in each neighborhood to measure the environment.

## Notebooks

- **Seth Markowitz:** Safety_Analysis.ipynb - Safety
- **Kyle Dailey:** Recreation_Analysis.ipynb - Recreation
- **Lucas Botelho:** Environment_Analysis.ipynb - Environment
- **Combined Notebook:** Final_Combined.ipynb - Our combined analysis, overall rankings, and conclusions.

## Our Approach

We decided to give each of our three metrics equal weight because we felt that safety, recreation, and the environment were all important factors when determining the best neighborhood. We ranked each neighborhood based on the three individual metrics and then averaged their rankings to determine an overall winner.

## Results and Conclusion

Based on our combined analysis, **Highland Park** ranked first overall. However, just because Highland Park ranked first based on the data we used doesn't mean that it's objectively the best neighborhood in Pittsburgh. Just off of these metrics, it does, but it simply performed the best overall across the metrics we chose and doesn't reflect every important factor. Everyone has different priorities when it comes to where they live, and using different datasets or metrics could lead to a completely different result.
