## Data
The initial experiment uses imported Toast sales for 10 selected dishes, from April 15, 2024 to November 27, 2026. Non-food items and sides were excluded where possible. Two pairs of gyro item IDs were combined for the experiment; their different prices should be confirmed with the restaurant.

The daily-sales CSV is private and is not committed to the repository. Days without recorded sales were treated as zero, although the item may have been unavailable.

## Baselines
We compared two 14-day forecasts using 12 weekly historical starting points:
* Seasonal naive: repeat the previous week’s daily sales.
* Moving average: use the average daily sales from the previous 28 days.


|Baseline | WAPE|
|-- | --|
|Seasonal naive | 52.1%|
|Moving average | 40.0%|

## Knowledge:
* WAPE measures total error relative to total actual sales. A WAPE of 40% means the total absolute error was 40% of total units sold. Lower is better.
* Bias shows whether forecasts tend to be too high or too low. Positive means over-forecasting; negative means under-forecasting. Closer to zero is better, but high and low errors can cancel each other out.
* MASE compares forecast error with a simple baseline. In our script, below 1 means the error is smaller than the typical seasonal-naive error in the training history.

Lower WAPE is better. These are preliminary results, not an XGBoost comparison.

## As of November 29 : 
<img width="559" height="379" alt="image" src="https://github.com/user-attachments/assets/558d248b-9443-44b4-b2d5-bbeed01bbadb" />

## Ingredient forecast (issue #184)

The ingredient forecast is built from the dish forecast. For each day, every dish's **P10**, **P50** and **P90** is multiplied by the grams per plate in its recipe, and the results are added up per ingredient. Extras from modifiers use each dish's average over the **28 days** before the forecast starts.

> [!WARNING]
> **Known limit: the band is too wide.**
> Adding up the dishes' P10s (and P90s) assumes every dish has a slow (or busy) day at the same time, which rarely happens. So an ingredient's real likely range is narrower than the page shows. The middle estimate (**P50**) is not affected.
> A narrower band would need a forecast of all dishes together, which the current dish model doesn't give.

Details: [`docs/development/ingredient-usage.md`](https://github.com/powr-soen-490/powr/blob/master/docs/development/ingredient-usage.md)
