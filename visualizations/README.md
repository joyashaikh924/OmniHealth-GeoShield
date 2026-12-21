# OmniHealth GeoShield Visualizations

This folder contains exploratory data analysis (EDA) charts and interactive dashboard screenshots from the **OmniHealth GeoShield** geospatial healthcare explorer for Maharashtra (covering **13,943** recorded facilities across **35** districts and **18** facility types).

## Included Visuals

### Exploratory Geospatial & Statistical Charts
* **Maharashtra District Boundaries:** Base administrative boundary map of Maharashtra districts used for spatial joins and choropleth mapping.
* **Coordinate-Screened Healthcare Facility Locations:** Spatial point-distribution plot of valid facility coordinates across the state.
* **Recorded Healthcare Facilities by Maharashtra District:** Choropleth heatmap illustrating facility density across districts, highlighting high concentrations in western regions (such as Nashik, Pune, and Thane).
* **Top 15 Districts by Recorded Healthcare Facilities:** Ranked bar chart comparing total facility counts across leading districts, led by Nashik, Pune, Thane, and Ahmadnagar.
* **Healthcare Facilities by Type:** Distribution bar chart across all 18 facility categories, showing SubCentres (>10,000 records) and Primary Health Centres (~2,000 records) as the dominant tiers.

### Interactive Streamlit Application Views
* **Dashboard Overview & Clustered Map:** State-wide interactive view displaying summary metrics (`13,943` facilities, `35` districts, `18` facility types) alongside clustered regional facility counts.
* **Filtered Map & Sidebar Controls:** Example query filtering for `Civil Hospital/General Hospital` facilities in `mumbai`, dynamically updating plotted map markers.
* **Dynamic Filtered Charts & Records Table:** Real-time breakdown bar charts (`Facilities by type` and `Facilities by district`) paired with a searchable data table listing facility names, taluka details, and geographic coordinates.
