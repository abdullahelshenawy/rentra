# Rentra — Egyptian apartment rent estimator

Rentra estimates the monthly rent of an apartment in Egypt from its size, location and amenities. It was built as my graduation project: one Python file that cleans a rental-listings dataset, trains a CatBoost model, and serves the result through a small Flask web app.

## How it works

1. **Data.** A listings dataset of Egyptian apartments for rent. The app filters it to monthly rentals and builds features from size, bedrooms, bathrooms, property type, city, district, compound, region, coordinates, distance to the city centre, and a set of 18 amenity flags.
2. **Model.** A `CatBoostRegressor` with the categorical columns declared natively, so district and property type are handled without one-hot encoding. The model is trained once and cached to `model.joblib` with its metadata.
3. **Evaluation.** The model is scored on a 20% holdout, never on the data it was trained on.
4. **App.** Flask serves a single-page interface: a rent estimate, an interactive Leaflet map by district, user accounts stored in SQLite, and a saved prediction history per user.

## Results

R² 0.89 on a held-out 20% of the data.

## Stack

Python · Flask · CatBoost · pandas · scikit-learn · SQLite · Leaflet · HTML/CSS/JavaScript

## Run it locally

```bash
pip install -r requirements.txt
python app.py          # first run trains the model and caches it
python app.py --train  # force a retrain
```

Then open `http://127.0.0.1:5000`.

The dataset is not included in this repository.

## Limitations

- The map is area-level: districts and compounds are mapped by name, not by coordinates per listing.
- Some thin districts have few listings, so their estimates are less reliable.
- The estimate is a single point prediction, not a calibrated confidence range. That is the next thing I would add.
