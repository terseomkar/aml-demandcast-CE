# aml-demandcast-CE

## What is the project?

This repository is the first step in building DemandCast — an individual machine learning project to forecast hourly taxi demand by pickup zone for New York City Yellow Taxi service. In this assignment we set up a clean, reproducible project environment, organize files for professional ML development, and perform an initial exploratory analysis of the dataset that will guide feature engineering and modeling over the next four weeks.

## What is the data?

We use the NYC Yellow Taxi trip dataset (pickup timestamps, pickup/dropoff locations, trip metadata, fares, and related fields) aggregated to hourly counts per pickup zone. The raw data files and any lookup tables (e.g., taxi zone lookup) are placed in the `data/` directory. During exploration you will inspect distributions, temporal patterns (hourly, daily, weekly), spatial differences across zones, and basic quality checks (missing values, anomalous trips) to inform preprocessing.

## What are we predicting?

The target for DemandCast is the hourly taxi demand (the number of pickups) for each pickup zone. Models will produce per-zone, per-hour forecasts that can be used for resource planning, demand-response strategies, or downstream routing/dispatch experiments. Evaluation will focus on per-zone accuracy and aggregated demand metrics over relevant horizons.

---

If you want, I can also add a minimal "Getting started" section with setup commands and repository structure notes.
