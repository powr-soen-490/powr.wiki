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


## As of november 29 : 
<img width="559" height="379" alt="image" src="https://github.com/user-attachments/assets/558d248b-9443-44b4-b2d5-bbeed01bbadb" />
