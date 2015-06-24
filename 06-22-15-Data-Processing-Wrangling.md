###ReferenceUSA Data

The first filter required removing businesses in RefUSA that were not located within the five boroughs.  RefUSA data contained several businesses with lat/lngs that place them in eastern Long-Island and parts of New Jersey.  After removing non-NYC based businesses, we grouped the data based on SICD, PNATITL, county/borough, and census tract and extrapolated the sum and median of both annuals sales volume (SLSVDT) and employee count (EMPSDT).  Median was used instead of the average to address several businesses that do not fall within the definition of small businesses.  For example, a business such as Bank of America with several hundred millions of dollars in annual revenue and thousands of employees far exceed the threshold of of small businesses.  Also, we decided to continue on with our analysis at the census tract level versus the census block level as Citigroup provided us with a minimum household income of $55,000.    

The resulting dataframe (df) provides us with a hierarchy of summary statistics at the census tract level.  The PNATITL code is a broader category than the SICD code.  The dataset in this form contained 4,500+ SICD codes grouped into 940+ PNATITL codes.  Unfortunately, we felt that this level of granularity would be too much for our use-case, therefore we appended one of the 24 NAICS codes to each PNATITL-SICD combination.  This data structure will allow us to present users with higher-level categorizations, and iteratively work their way down to the appropriate business category.  

After merging the NAICS codes, we proceeded to append the shapefile polygons for the census tract linked to each NAICS-PNATIL-SICD combination.  The first step was reading the NYC census tract shapefiles using GeoPandas.  The dataframe loaded via GeoPandas contained the borough and census tract code for each polygon; these two attributes were used to append the polygon points.  

In its current form, this dataframe contains over 150 thousand observations for each year between 2010 and 2014 and with the inclusion of the polygon points, is too large to convert into a geojson file.  To work around this issue, we decided to create hierarchy of directories based on the NAISC, PNATITL, and SICD codes.  This will keep our Mapbox visualization from having to load and parse an extremely large file which can be too expensive for the front-end.  

For example, mobile food trucks would fall into the following hierarchical directory structure: ~/2010/ACCOMMODATION AND FOOD SERVICES/MOBILE FOOD SVCS.  Another example would be vocational computer training courses: ~/2010/EDUCATIONAL SERVICES/COMPUTER TRAINING.  Again, the hierarchy of data is first the year, NAICS, SICD, followed by the geojson file for SICD code.  

The geojson files contains polygon points for each census tract but also other attributes specific to that business category in that area.  The following is a list of all attributes and their definitions:

* SLSVDT_SUM: Aggregate sales volume for specific business type in census tract 
* SLSVDT_MED: Median sales volume for specific business type in census tract 
* EMPSDT_SUM: Aggregate number of employees for specific business type in census tract 
* EMPSDT_MED: Median number of employees per business for specific business type in census tract 
* count_SUM: Number of businesses to fall in specific business type in census tract
* Shape_Area: Area of census tract in square feet 
* Geo_COUNTY: Borough/county code 
* SHP_BOROUGH: Borough/county name 
* SHP_CENSUS_TRACT: census tract number 
* NTAName: Neighborhood name
* NAICS_LABEL: North American Industry Classification System code 
* PNACODE: Primary NAICS code 
* PNATITL: Primary NAICS Title label 
* PRMSIC: Standard Industrial Classification code 
* SICD: Standard Industrial Classification 
* lmi_ct: Median Household Income from ACS-5 Year (07-11) 
***