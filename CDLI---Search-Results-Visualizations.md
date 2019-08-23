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
In this GSoC project, 6 different visualizations along with a general stats page have been constructed, all of which are responsive to screen sizes. Appropriate fallback images together with a friendly text message had also been added to be displayed when a user has disabled JavaScript, which is a requirement to toggle all the visualizations since they are built on top of D3.js, a JavaScript Library.

Apart from that, few selections of attributes combination have also been specified as a `select` dropdown in the Line Chart and the Choropleth Map so that our users can view different combinations of attributes in the same visualization easily.

Although the queries to retrieve data from the database are optimized in the best way possible from my side, there is still a scope of little improvements by minimizing the time and space tradeoffs at a few places for one or two visualizations.

Further, the set of attributes used currently can only explain the information about certain categories of data selected to be used on the visualization via the voting done in this [Google form](https://docs.google.com/forms/d/13gl6IEAslV6nRi_9c-Ay7lcTZfST9iYG5rxKgE83-C0/). It would be better to try other remaining attributes available in our CDLI database too in order to provide more information to our users in a visual, easy and interactive way. 

## Usecases
This GSoC project will help the CDLI users in getting a quick and clear understanding of the information about the artifacts related to their searches. The visualizations will help the user in analyzing large volumes of artifacts related data in an understandable and coherent way, which in turn helps them draw conclusions and insights without going through entire data which is almost impossible (as we currently have 334,540 artifacts and 1,538,442 publications). This will save the time of visitors to our site and help them identify emerging trends in the data. Without these graphical representations, relationships & patterns within digital assets and highly correlated parameters cannot be identified. Also, the human brain tends to process visual information far more easily than written information, providing faster comprehension of relationships and longer remembrance of data statistics.

The ability to statistically visualize a very large historical corpus will also aid CDLI in garnering further interest from academics and general audiences.

## Future plans
I plan to be a long-time contributor to CDLI and wish to mentor the organization in coming year events if given the opportunity. I would also be available in case any help is required with further improving my current project or in general with any task which falls under any of my areas of expertise. 

## Experience
I had an amazing experience during GSoC 2019 with CDLI. My mentors were very helpful and supportive. They guided me with whatever help I required and suggested various ways in which I could improve my work so that it can be helpful to a large number of CDLI users including those who are differently-abled. 

Further, I also learned a lot about D3.js and most of the related things which can be done with the power of D3.js.