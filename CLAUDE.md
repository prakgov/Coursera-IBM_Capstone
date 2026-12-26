# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Two standalone Jupyter notebooks from the IBM Data Science certification, plus PDF reports. There is no package, build, linter config, test suite or requirements file. `_config.yml` only sets the GitHub Pages theme, which renders `README.md`.

- `project/popularVenues_Toronto.ipynb`: the original exercise. Clusters Toronto neighborhoods by venue category.
- `project/marketHotspots_Helsinki.ipynb`: the capstone. Adapts the Toronto approach to find locations for a chain of Indian restaurants. The PDFs in `report/` document this one.

The notebooks share no code. `getNearbyVenues` is duplicated with different defaults (radius 1000 m in Toronto, 500 m in Helsinki) and column names (`Neighborhood` vs `District`).

## Running

The notebooks were last run on Python 3.9 (kernel display name `py39`). Dependencies, inferred from imports: `numpy pandas lxml requests beautifulsoup4 geocoder geopy folium scikit-learn matplotlib python-dotenv`, plus Jupyter.

Execute to a copy, so the committed outputs survive:

```bash
jupyter nbconvert --to notebook --execute --allow-errors --output-dir <dir outside the repo> project/marketHotspots_Helsinki.ipynb
```

`--allow-errors` is needed for Helsinki: two cells in section 1.2.1 raise `AttributeError` on purpose to show a district that has no coordinates. It also hides real failures, so check the outputs afterwards.

- **Credentials:** `CLIENT_ID`, `CLIENT_SECRET`, `VERSION` (`20201201` in the recorded run) and `LIMIT` for Foursquare come from a `.env` file. The path `coursera-ibm_capstone/.env` is relative to the kernel's working directory, so it resolves only from the repo's parent directory (and only on a case-insensitive filesystem). The "Keys Import : Nailed It!" message appears if *any one* of the four is set.
- **Live data:** every run calls Wikipedia, Nominatim and the Foursquare v2 `venues/explore` endpoint. Nothing is cached, and venue results vary by day, so the committed outputs and the counts written in markdown cells are a snapshot that a rerun will not reproduce. Do not overwrite or clear them casually.

## Pipeline

Both notebooks start the same way: scrape place names from Wikipedia, geocode with Nominatim, fetch venues from Foursquare, one-hot encode `Venue Category`, take the mean per area, then rank the top 10 categories. They then diverge:

- **Toronto** keeps only boroughs whose name ends in "Toronto", then runs KMeans (`k=4`) on the per-neighborhood category frequencies and maps the clusters.
- **Helsinki** does no clustering model. It joins the top 10 categories back to actual venues (`ranked_venues_df`) and averages their coordinates into one "Popularity Centre" per district. Districts are then split into three zones:
  - Red: an Indian restaurant among the top 10 category venues
  - Blue: an Indian restaurant in the district, but not in the top 10
  - Green ("Benefit Zone"): no Indian restaurant

"Indian restaurant" means Foursquare category `Indian Restaurant` *or* `Himalayan Restaurant`.

## Things that break easily

- **Helsinki cleanup is hardcoded to past geocoder results.** Districts are removed by name and bad coordinates by exact float value (section 1.2.2), so any change in Nominatim's answers raises `ValueError` or misaligns `districts`, `lats` and `longs`. The district list itself is a slice of page link titles from `Ala-Malmi` to `Ylä-Malmi`.
- **Toronto geocoding failures are silent.** When a postal code returns `None`, the loop appends the previous row's coordinates.
- **Toronto drops the venue category named `Neighborhood`** before adding its own `Neighborhood` column. Without that, `groupby` fails.
- **Helsinki needs pandas < 2.** `groupby('District')['Venue Latitude', 'Venue Longitude']` uses tuple-style column selection, which pandas 2 removed.
- **Toronto's cluster-label cell is not rerunnable.** It inserts a column in place, so a second run raises `ValueError`.
- **Some files named in Toronto's markdown do not exist** (`selectBoroughs.py`, `nearbyVenues.py`, `hoodVenues.py`, `popularVenues.py`, `secret.py` and the `.pkl` files). They are notes on a script split that is not in the repo.

## Editing notebooks

The files are large because of embedded folium maps and outputs. Print only each cell's `source` with a short script instead of dumping the raw JSON.
