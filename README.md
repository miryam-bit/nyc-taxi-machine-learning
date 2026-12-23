# NYC Taxi Machine Learning

Three machine learning tasks on New York City yellow taxi trips from January 2015: predicting fares, classifying demand and finding pickup zones.

| Notebook | Task | Models | Main result |
|---|---|---|---|
| [1. Fare regression](notebooks/1_fare_regression.ipynb) | Estimate the fare of a trip | Linear Regression, Random Forest | Random Forest: R² 0.942, mean error $0.45 |
| [2. Demand classification](notebooks/2_demand_classification.ipynb) | Label demand as HIGH or LOW | Logistic Regression, Decision Tree | Decision Tree: 99.6% accuracy (see Limitations) |
| [3. Pickup clustering](notebooks/3_pickup_clustering.ipynb) | Find areas with many pickups | K-Means | 5 zones, silhouette score 0.44 |

## 1. Fare regression

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 0.662 | 2.578 | 0.927 |
| Random Forest | 0.446 | 2.304 | 0.942 |

Trip distance and trip duration matter most.

![Actual and predicted fares](images/fare_actual_vs_predicted.png)

## 2. Demand classification

Each weekday and hour is labelled HIGH if it has more trips than the median, and LOW if not. The evening rush (17:00 to 19:59) is the busiest period.

![Demand by weekday and hour](images/demand_grid.png)

## 3. Pickup clustering

K-Means groups the pickup locations into five zones. The two busiest are in and around Midtown and Lower Manhattan. The two quietest are centred near LaGuardia and JFK airports.

![Pickup zones by activity](images/pickup_zones.png)

## Limitations

- **The demand score is not a forecast.** The label is made from the weekday and hour, and the model also receives them, so it mostly learns the labelling rule.
- **Fares cannot be predicted before a trip with this version.** It uses the trip duration and average speed, which are only known afterwards.
- **Some weekdays appear more often.** January 2015 had five Thursdays, Fridays and Saturdays, and four of each other day, which raises their trip counts.
- **The notebooks use different amounts of data:** 168,257 trips for regression, 430,872 for classification and 1,000,000 for clustering.

## Run it

1. Install the packages: `pip install -r requirements.txt`
2. Get the January 2015 yellow taxi file with pickup coordinates, `yellow_tripdata_2015-01.csv`. It is too large for GitHub.
3. Put it in the `notebooks` folder and open a notebook with Jupyter.

The clustering notebook was made in Google Colab. To run it on your computer, skip the first two code cells and change the `/content/` paths used to save the charts.

## Built with

Python, pandas, scikit-learn, Matplotlib and Seaborn.

## Author

Miryam Harajly
