# Future plan: restaurant zones dashboard

Status: planned, not started.

## Goal
Rebuild [Market Hotspots in Helsinki](../project/marketHotspots_Helsinki.ipynb) as an interactive dashboard (e.g. Streamlit) that shows red, blue and green competition zones for any type of restaurant.

## Decisions
| Topic | Decision | Why |
|---|---|---|
| Repository | New repository, not a fork | This repo is a finished certificate project with a fixed snapshot of results. The dashboard needs modules, tests and deployment. |
| Scope | Finland first, with city and cuisine as inputs | Adding other countries later is then mostly a matter of loading more data. |
| Data | Downloadable dataset instead of live API calls | Results become reproducible and do not depend on API quotas. |
| Method | Keep the zone rules, KMeans optional | Zones measure competition. KMeans only finds areas that are similar. |

## Data sources
| Source | Role | Notes |
|---|---|---|
| [Foursquare OS Places](https://huggingface.co/datasets/foursquare/fsq-os-places) | First candidate | Global, Apache 2.0. Access requires registration. |
| [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Overpass_API) | Backup or cross-check | Free with attribution (ODbL). Public Overpass servers are not meant for commercial or heavy use. |
| Foursquare live API | Not planned | Small free allowance, and results change over time. |

## Zones
For a chosen cuisine, each district is:
- **Red (major competition):** the cuisine is among the district's top 10 venue categories
- **Blue (minor competition):** the cuisine is present, but not in the top 10
- **Green (benefit zone):** the cuisine was not found

Green does not prove opportunity. It can also mean no demand or missing data, so the dashboard should show a demand signal next to each zone, such as population or total restaurants.

KMeans could later help to find green districts whose venue mix resembles red ones: similar areas that have no competitor yet.

## Steps
- [ ] Write a short high-level design
- [ ] Check the dataset's coverage of Finnish restaurants and cuisines
- [ ] Confirm the data source, or switch to the backup
- [ ] Create the new repository and link the two READMEs
- [ ] Build the zone logic with tests
- [ ] Build and deploy the dashboard
