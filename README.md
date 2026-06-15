# BA T3 Lounge Demand Forecasting

A data science project completed as part of the British Airways Forage virtual
experience programme. The task involves building a lookup table to estimate
lounge eligibility across different passenger loyalty tiers for flights
operating from Heathrow Terminal 3 (T3).

## Task Overview

British Airways needs to forecast how many passengers will be eligible to use
each lounge tier on a typical day at T3, without relying on exact flight or
aircraft details. The goal is a simple, reusable model that can be applied to
any future schedule.

The three lounge tiers are:
- **Tier 1** - Concorde Room (hypothetical at T3 - no facility currently exists)
- **Tier 2** - First Lounge
- **Tier 3** - Club Lounge

## Approach

Flights were grouped by **haul type** (SHORT / LONG) after testing seven
candidate grouping strategies (HAUL, TIME_OF_DAY, ARRIVAL_REGION, and
combinations). HAUL alone matched or outperformed all alternatives on a
held-out validation set, while being the simplest and most stable model.

Tier eligibility rates were derived by normalising passenger counts against
total seat capacity, removing aircraft size as a confounding factor.

## Lookup Table

| HAUL  | Tier 1 % | Tier 2 % | Tier 3 % |
|-------|----------|----------|----------|
| LONG  | 0.22%    | 2.94%    | 11.20%   |
| SHORT | 0.34%    | 4.35%    | 16.71%   |

To apply: `eligible_pax = (rate / 100) × total seats on the flight`

## Data

- **Source:** British Airways Summer Schedule 2025 (Heathrow Terminal 3)
- **Period:** April - October 2025 (~2 seasons)
- **Flights:** 10,000
- **Note:** Rates are derived from spring/summer/early-autumn data. Winter
  and early spring patterns may differ and the model should be recalibrated
  if applied to those periods.

## Files

| File | Description |
|---|---|
| `explore.ipynb` | Main notebook - data split, model building, validation, apply set, business case |
| `eda.ipynb` | Exploratory data analysis - distributions, correlations, tier rate breakdowns |
| `report.md` | Full written report with methodology and Concorde Room recommendation |

## Validation Results

| Tier | MAE (passengers) | MAE as % of avg aircraft |
|---|---|---|
| Tier 1 | 0.77 | 0.34% |
| Tier 2 | 4.16 | 1.84% |
| Tier 3 | 12.62 | 5.60% |

## Business Case Finding

Projected Tier 1 volume on long-haul T3 flights averages **14.9 eligible
passengers per day**, with peak and off-peak demand differing by less than 2%
(14.8 vs 15.0). There are zero days in the schedule with no Tier 1 demand.
The analysis supports escalating a business case for a Concorde Room at T3.
