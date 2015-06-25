# Intro


# Theoretical Understanding

[Who Creates Jobs? Small vs. Large vs. Young] (http://www.mitpressjournals.org/doi/pdf/10.1162/REST_a_00288)(May 2013)

The authors investigate a commonly held belief, which largely impacts public policy, that small businesses employ the most employees. Using the Census' Longitudinal Business Database, there was a subtle inverse relationship between firm size and net growth, which supports this belief. However, once controlling for firm age, this relationship disappeared and in some cases reversed (which can be attributed to high separation at small firms.)
Key statistics: "Firms that are over 10 years old and have more than 500 workers account for about 45% of all jobs in the U.S. private sector. In turn, we show that these large, mature firms account for almost 40% of job creation and destruction. The share of jobs created and destroyed by different groups of firms is roughly their share of total employment. An important exception in this context is the contribution of firm start-ups: they account for only 3% of employment but almost 20% of gross job creation." This finding demonstrates the importance of start-ups and the catalytic potential in fostering their success.

[The Role of Entrepreneurship in US Job Creation and Economic Dynamism](http://pubs.aeaweb.org/doi/pdfplus/10.1257/jep.28.3.3) (Summer 2014)

The authors attempt to quantify the impact of start-ups' employment, and find the resulting analysis to be incredibly noisy. Many start-ups do not succeed, yet the few that do contribute disproportionately in terms of employment and revenue. These baseline findings complicate policy recommendations and enactments which seek to prioritize the growth of potentially high-impact new companies

[Job Creation and Destruction: Microeconomic Evidence and Macroeconomic Implications](http://www.nber.org/chapters/c10974.pdf) (January 1990)

The paper summarizes baseline workforce trends, such as the propensity for job separation following a year of work and routine turnover within an establishment. These trends have vast macroeconomic impact when experienced across all firms. The authors found that costs associated with churn, hiring, and displacement all posed significant friction for individual firms. This friction can largely be credited for more robust market dynamics in periods of flux

# Data Sources + Wrangling

The first filter required removing businesses in RefUSA that were not located within the five boroughs. RefUSA data contained several businesses with lat/lngs that place them in eastern Long-Island and parts of New Jersey. After removing non-NYC based businesses, we grouped the data based on SICD, PNATITL, county/borough, and census tract and extrapolated the sum and median of both annuals sales volume (SLSVDT) and employee count (EMPSDT). Median was used instead of the average to address several businesses that do not fall within the definition of small businesses. For example, a business such as Bank of America with several hundred millions of dollars in annual revenue and thousands of employees far exceed the threshold of of small businesses. Also, we decided to continue on with our analysis at the census tract level versus the census block level as Citigroup provided us with a minimum household income of $55,000.

The resulting dataframe (df) provides us with a hierarchy of summary statistics at the census tract level. The PNATITL code is a broader category than the SICD code. The dataset in this form contained 4,500+ SICD codes grouped into 940+ PNATITL codes. Unfortunately, we felt that this level of granularity would be too much for our use-case, therefore we appended one of the 24 NAICS codes to each PNATITL-SICD combination. This data structure will allow us to present users with higher-level categorizations, and iteratively work their way down to the appropriate business category.

After merging the NAICS codes, we proceeded to append the shapefile polygons for the census tract linked to each NAICS-PNATIL-SICD combination. The first step was reading the NYC census tract shapefiles using GeoPandas. The dataframe loaded via GeoPandas contained the borough and census tract code for each polygon; these two attributes were used to append the polygon points.

In its current form, this dataframe contains over 150 thousand observations for each year between 2010 and 2014 and with the inclusion of the polygon points, is too large to convert into a geojson file. To work around this issue, we decided to create hierarchy of directories based on the NAISC, PNATITL, and SICD codes. This will keep our Mapbox visualization from having to load and parse an extremely large file which can be too expensive for the front-end.

For example, mobile food trucks would fall into the following hierarchical directory structure: ~/2010/ACCOMMODATION AND FOOD SERVICES/MOBILE FOOD SVCS. Another example would be vocational computer training courses: ~/2010/EDUCATIONAL SERVICES/COMPUTER TRAINING. Again, the hierarchy of data is first the year, NAICS, SICD, followed by the geojson file for SICD code.

# Mapping

Our final deliverable will be an interactive map of New York City displaying the data described in the data section. The user will select the year and industry they are interested in. They then will select the attribute they want mapped and the tool will generate a choropleth map over New York City. We will use census tracts for the geographies. We will add a tooltip to display further information when you click on a census tract.

So far we have experimented with Mapbox Studio to familiarize ourselves with its basic functionality. Now we are learning how to use Mapbox.js to incorporate javascript functionality. We need to learn how to create layers based on our geoJSON data and how to query that data.

# Next Steps

During recent several weeks, we are paying attention to the QWI datasets in order to get much more information. After figuring out what expressed by the column names, pulling out some of the columns and unifying them according to the census tract, we decided to jump out of the QWI datasets since there are not very much meaningful information we can extract from them.

From the perspective of data integration and analysis, we are trying to dig for information from the datasets of LODES, we plan to incorporate LODES data into our database. And it may need to be integrated for census tract after we check out what columns are available and helpful. We’ll also incorporate the data with datasets we worked out previously to see if it is matched with the refUSA and Census data. A data dictionary will be generated to make it legible. Once we have our final dataset we may do some statistical modeling to determine which attributes contribute most to successful business in an area. We can also narrow this analysis to LMI businesses.

From the perspective of data visualization, we are going to make it available for user to select the attributes they want to visualize. Then the data visualization shows the years available for those attributes and the user can select the years they want to have a look. And a hover tool can show the time series for an individual census tract. Also we are formulating a map showing which census tracts are holding low median income to support the further analysis.

According to our task management schedule, we are expected to complete all the targets one week before the final presentation and make it one week available for us to finish the report, do the general reviewing and revising. Also, we’ll prepare for the final presentation especially Q&As within the last week before July 24th.
