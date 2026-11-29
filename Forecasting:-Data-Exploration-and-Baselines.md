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


Lower WAPE is better. These are preliminary results, not an XGBoost comparison.


