# OmniHealth GeoShield

### Understanding Healthcare Facility Distribution Across Maharashtra

## About the Project

OmniHealth GeoShield is a project I built to explore how healthcare facilities are distributed across different districts of Maharashtra.

The idea was to take healthcare facility data, combine it with geographical information and use maps and visualisations to understand the distribution better. While working on it, I explored data cleaning, geographical coordinates, district boundaries and spatial analysis using Python.

## What I Worked On

- Collected and explored healthcare facility records for Maharashtra.
- Cleaned the data and removed duplicate entries.
- Standardised district names to make the datasets easier to combine.
- Checked geographical coordinates to identify records outside the selected Maharashtra boundary range.
- Used GeoPandas to compare facility locations with district boundaries.
- Analysed the number and types of healthcare facilities across districts.
- Created maps and visualisations to make the results easier to understand.

## Dataset Overview

The project uses two main datasets:

1. **Healthcare Facility Dataset:** Contains information about healthcare facilities, including their names, categories, districts and geographical coordinates.
2. **Maharashtra District Boundary Dataset:** Contains geographical boundaries used to map facilities to their respective districts.

## Tools and Technologies

- Python
- Pandas
- NumPy
- GeoPandas
- Matplotlib
- Folium
- Plotly
- Streamlit

## A Few Results

- Started with 13,949 healthcare records for Maharashtra.
- Removed duplicate entries, leaving 13,943 records for analysis.
- Worked with geographical boundaries covering 35 districts.
- 13,731 records passed the initial coordinate screening.
- Used spatial analysis to identify records whose recorded district did not agree with the district identified through geographical boundaries.

The coordinate checks and spatial comparisons were used for data validation. They should not be interpreted as machine learning accuracy or as a measure of actual healthcare accessibility.

## Project Structure

```text
OmniHealth-GeoShield/
│
├── OmniHealth_GeoShield.ipynb
├── README.md
├── requirements.txt
│
├── outputs/
│
└── screenshots/
```

## Running the Project

1. Download the notebook from this repository.
2. Open it in Google Colab.
3. Upload the healthcare dataset and district boundary files.
4. Install the required libraries if they are not already available.
5. Run the notebook cells in order.

## What I Learned

Working on this project gave me an opportunity to explore geospatial analysis beyond regular data analysis. I got to work with geographical datasets, understand how spatial joins work and learn how maps can make location-based data easier to interpret.

## Note

This is an educational project focused on exploring healthcare facility distribution. The analysis does not establish the quality of healthcare services or actual accessibility for people living in different districts.
