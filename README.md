# Weight loss: separating signal from noise

Body weight varies within a single day. This project estimates that variation, removes it from the measurements, then assesses the real weight loss of one person followed for two weeks.

![Weight over time, corrected for time of day](docs/poids-corrige.png)

*Weight in kg over phase 2. Red: raw measurements. Blue: corrected for the time of day.*

## Method

1. **Phase 1**: 80 weigh-ins at different times, to model the daily variation (LOESS)
2. **Correction**: that variation is removed from the 15 measurements of phase 2
3. **Phase 2**: linear regression on corrected weight, then on fat mass

## Results

| Measure | Estimate |
|---|---|
| Average gap between 8 am and 8 pm | +0.37 kg |
| Weight loss | 0.163 kg per day (R² = 0.72, p < 0.001) |
| Fat loss over the period | 1.88 kg |

## Limits

With one person and 15 measurements in phase 2, the result does not generalise. Fat mass varies a lot from day to day, so that estimate is fragile.

## Run it

Open `Laifi_Oussama.Rmd` in RStudio, with `poids.xlsx` in the same folder. The rendered version is `Laifi_Oussama.html`, in French.

**Stack**: R, dplyr, ggplot2, lubridate, R Markdown
