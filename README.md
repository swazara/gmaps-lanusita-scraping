# Lanusita District: Local Business Analysis

What commercial activity information can we obtain from public map data?
This proof of concept explores which businesses exist in a small district
of Lanús (Buenos Aires, Argentina), where they are and when they are busiest.

![Popular Times Dashboard](data/Locations_Pop_Times.jpeg)

![Store Types Distribution Dashboard](data/Locations_By_Type.png)

## How it works

1. **Extract:** query the Google Places API over a grid of points, to get
   around the result limit of a single search.
2. **Enrich:** scrape "Popular Times" data for the places that show it.
3. **Clean:** structure business types, opening hours and locations with Python.
4. **Visualize:** explore the results in an interactive Power BI report.
   
   

## Explore

- [Notebook](https://nbviewer.org/github/swazara/gmaps-lanusita-scraping/blob/main/Lanusita%20Dystrict%20Project.ipynb): extraction and cleaning, step by step.
- `lanusita.pbix`: store types, peak hours and geographic distribution.

## Scope and limitations

- The study area is very small, so the results illustrate the method rather
  than support business decisions.
- "Popular Times" is only available for some places.
- Scraping Google Maps is against its Terms of Service and is fragile to page
  changes. A production version would need a licensed or open data source.
