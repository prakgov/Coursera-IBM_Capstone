# Coursera-IBM_Capstone
## Final Projects of IBM Data Science Certification 

## Tools and Technologies
* **Data sources** - *Wikipedia, FourSquare API*
* **Libraries** - *BeautifulSoup, re, pandas, geocoder, folium, requests, scikit-learn, matplotlib*
* **Techniques** - *Data Import, Data Extraction, Data Cleaning & Understanding, Geospatial Visualization, Clustering*

## [Popular Venues in Toronto](project/popularVenues_Toronto.ipynb)
### Overview 
**Popular Venues in Toronto** - Few selected Boroughs of Toronto, Canada are analysed for the top venue categories across each neighborhood within the Boroughs. The identified top venue categories are clustered based on venue category similarity across each neighborhood.

## [Market Hotspots in Helsinki](project/marketHotspots_Helsinki.ipynb)
### Overview
**Market Hotspots in Helsinki** - Extended the *popularVenues_Toronto* strategy towards an imaginary business problem of allocating profitable locations within the districts of Helsinki, Finland for a chain of Indian restaurants. Each district is placed in one of three zones, based on how much competition it has:
* **Red (major competition)** - an Indian restaurant is among the district's top 10 venue categories
* **Blue (minor competition)** - the district has an Indian restaurant, but not in its top 10 venue categories
* **Green (benefit zone)** - no Indian restaurant was found in the district

The saved results are a snapshot. Venue data from the FourSquare API changes over time, so a rerun will give different numbers.

### Reports
- [Project Report - Documentation](report/REPORT_BenefitZones-for-IndianRestaurants-in-Helsinki.pdf)
- [Project Report - Presentation](report/PRESENTATION_BenefitZones-for-IndianRestaurants-in-Helsinki.pdf)

## Future Plan
Rebuild *Market Hotspots in Helsinki* as an interactive dashboard (e.g. Streamlit) in a separate repository:
* **Any cuisine** - show the red/blue/green zones for any type of restaurant, not only Indian
* **Finland first** - start with Finnish cities, with the city as an input so that other countries can be added later
* **Open data** - use a downloadable dataset instead of live API calls, so that results are reproducible. First candidate: [Foursquare OS Places](https://huggingface.co/datasets/foursquare/fsq-os-places), once its coverage of Finland is checked
* **Demand signal** - show population or total restaurants next to each zone, since having no competitors does not prove there is demand

Details: [Future plan](docs/future-plan.md) | Open fixes: [TODO](docs/TODO.md)
