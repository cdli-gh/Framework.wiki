# CDLI - Search Results Visualization

## Overview
CDLI has rich geographical and temporal data at its disposal. Previously, this information was not fully utilized. Although the data schema is being improved, there were significant challenges in exploiting the new relationships available.

Through this project, temporal and geographical data are presented to users in an interactive manner, giving them a new way to browse and discover information. The temporal and geographical data are coupled with other information such as text genre, language, region in which they were discovered and periods, and displayed through D3.js, a JavaScript library for producing dynamic, interactive data visualizations in web browsers.

## Objectives Accomplished
1. Create Pluggable visualizations for search results using D3.js
    * Bar Chart
    * Donut Chart
    * Radar Chart
    * Line Chart
    * Dendrogram Chart
    * Choropleth Map
2. Integrate the visualizations with the search results
3. Construct general stats page which gives the overall stats review of the entire database
4. Develop Stats Controller for retrieval of required data from the database to be displayed
5. Update UI of the framework
6. Document the entire code written during GSoC 2019

## Implementation 
### Week 1
- Develop Stats page UI
- Fetch the data to be displayed in the Stats page from the backend

### Week 2
- Get more familiar with D3.js
- Add D3.js to the framework
- Develop the Bar chart
- Develop a basic donut chart (Almost complete)

### Week 3
- Complete donut chart with Legend
- Develop the Radar Chart

### Week 4
- Develop the Line chart

### Week 5
- Add brush zoom to the line chart

### Week 6
- Fetch Dendrogram chart data and display the chart

### Week 7
- Learn the basics about the choropleth map and its corresponding attributes
- Construct a choropleth map with the data provided for regions and proveniences in GeoJSON file

### Week 8
- Fetch data from the database instead of JSON file to be displayed on the Map for proveniences
- Add tooltip to be displayed on hover
- Add background world map

### Week 9
- Develop Choropleth for regions after the data for regions was made available in the database
- Remove small glitches in the choropleth map
- Set initial zoom levels in the map
- Make the table in artifacts page responsive (not a viz task)

### Week 10
- Complete the addition of remaining components to the map
- Integrate all the viz into the advanced search results page

### Week 11
- Add select dropdown feature to toggle between different categories in the line chart (via AJAX update)
- Add select dropdown feature to toggle between sites and proveniences in the choropleth map
- Add Zoom In/Out and reset functionality to the choropleth map
- Update the approach for plotting the sites from path-based to circle based so as to tune the radius of the points used for representing the sites
- Remove bug in the number of regions selector in Radar Chart
- Modify linear scale to logarithmic in Bar Chart
- Compile all the separate d3 codes into a single d3-compiled.js file

### Week 12
- Made visualizations responsive
- Added tooltip to Bar and Donut Chart
- Document the code
- Change the radial scale of the Radar chart
- Add `noscript` fallback images and texts to be displayed when js is disabled
- Sort periods in the line chart

## Results
### Stats Page
![Stats Page](https://github.com/cdli-gh/images/blob/master/stats/stats.png)

### Bar Chart
![Bar Chart](https://github.com/cdli-gh/images/blob/master/viz/bar.png)

### Donut Chart
![Donut Chart](https://github.com/cdli-gh/images/blob/master/viz/donut.png)

### Radar Chart
![Radar Chart](https://github.com/cdli-gh/images/blob/master/viz/radar.png)

### Line Chart
![Line Chart](https://github.com/cdli-gh/images/blob/master/viz/line.png)

### Dendrogram Chart
![Dendrogram Chart](https://github.com/cdli-gh/images/blob/master/viz/dendrogram.png)

### Choropleth Map
![Choropleth Map](https://github.com/cdli-gh/images/blob/master/viz/choropleth.png)

### Advanced Search Results
![Advanced Search Results](https://github.com/cdli-gh/images/blob/master/advanced%20search/advanced%20search.png)

## Contributions
My major contributions during GSoC can be found in the following links
* https://gitlab.com/cdli/framework/merge_requests/21
* https://gitlab.com/cdli/framework/merge_requests/17
* https://gitlab.com/cdli/framework/merge_requests/16

Some other contributions can be found [here](https://gitlab.com/cdli/framework/merge_requests?scope=all&utf8=%E2%9C%93&state=merged&author_username=amaaniqbal).

## Bonus tasks
* Revamp UI of the framework
* Develop Bar Chart
* Add Zoom In/Out and Reset feature to the Choropleth Map
* Add Select dropdown feature to toggle between different categories in the Line Chart

## Strengths and limitations

## Usecases

## Future plans

## Experience