# Pandemic

A small personal programming experiment from 2021–2022 exploring probability,
nonlinear phenomena and the spread of infections through a simplified population model.

## Background

The project was inspired by:

Shen & Bar-Yam (2020). *Pandemic Math: Stopping Outbreaks*. New England Complex Systems Institute.

https://necsi.edu/pandemic-math

I developed it out of personal interest in mathematical modelling and complex systems,
while experimenting with Java.

## Implementation

A simple console application that simulates stochastic infection events using a two-dimensional
matrix representing individuals and time.

Users can define population parameters, initial infections and infection probabilities,
run simulations and examine the resulting infection statistics.

## Known limitations

- Multiple infection events affecting the same matrix cell may be counted separately.
- The extinction simulation has no iteration limit and may not terminate.
- Infection probability and other input validation are incomplete.
- The model makes simplified assumptions about infection transmission.
- The statistical and epidemiological validity of the model has not been established.
- Console clearing is Windows-specific.
- No automated tests are included.

## Project status

This is a historical hobby project, preserved as an example of my earlier programming
experiments and personal interests.

It is not actively maintained and should not be used for epidemiological analysis,
scientific predictions or public health decision-making.

## Licence

MIT
