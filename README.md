# Practical Application 1: Will a customer accept the coupon?

## Problem statement

This project explores when drivers are most likely to accept in-vehicle coupons delivered to them while they are on the road. The data comes from a survey collected via Amazon Mechanical Turk and published in the UCI Machine Learning Repository. Each row represents a driving scenario (who is in the car, where they are going, what time it is, the weather, etc.) and whether the driver accepts a coupon for places like restaurants, coffee houses, carryout/takeaway, and bars.

## Data summary

The dataset (loaded from `data/coupons.csv`) contains thousands of driving scenarios with a target column `Y` indicating whether the coupon was accepted. We derive a clear `accepted` flag where `1` means the driver accepted the coupon (either right away or before it expired) and `0` means they rejected it. Additional engineered features, such as normalized coupon categories, time-of-day buckets, visit-frequency bands, and weekend indicators, help us compare acceptance patterns across different customer contexts in a business-friendly way.

## Key insights

- **Coupon types perform differently**: Some coupon categories (such as coffee houses and inexpensive restaurants) tend to have higher acceptance rates than more expensive, higher-commitment options.
- **Timing is critical**: Acceptance rates are often higher when coupons are offered at contextually relevant times (for example, coffee coupons in the morning and restaurant/bar coupons in the evening).
- **Social context boosts acceptance**: Drivers who are with friends or partners are more likely to accept leisure-oriented coupons than drivers who are alone or with children.
- **Trip purpose matters**: Coupons are more likely to be accepted when the driver is already headed somewhere fun (like a restaurant or bar) compared with commuting home.
- **Behavioral history is predictive**: People who frequently visit bars or coffee houses are more inclined to accept matching coupons, making historical behavior a valuable targeting signal.
- **High-value segments exist**: Combining factors like coupon type, time of day, passenger type, and destination reveals customer segments whose acceptance rates are significantly higher than the overall average.

## Recommendations

- **Align coupon type with time of day** to increase relevance (e.g., morning coffee coupons, evening restaurant/bar coupons).
- **Prioritize social driving situations** (with friends or partners) for leisure-focused offers, where acceptance tends to be higher.
- **Leverage visit-frequency data** to send more aggressive offers to frequent visitors and lighter, trial-focused offers to infrequent visitors.
- **Target trips with leisure-oriented destinations** by promoting restaurant and coffee coupons when the driver is already heading to dine or socialize.
- **Build campaigns around top-performing segments** identified in the analysis, using them as concrete audiences for marketing experiments.

## How to run

1. Place the dataset file at `data/coupons.csv` relative to the project root (create the `data` folder if it does not exist).
2. Open `Practical_Application_1.ipynb` in Jupyter (or VS Code/Cursor with Jupyter support).
3. Run all cells from top to bottom to reproduce the data cleaning, exploratory analysis, probability view, and business recommendations.

