#USI 2 Meeting Notes

## 3/31
What are the main streets? What are the similarities between main streets in different boroughs? 

We have information to zip code level (census and acs)

PLUTO has buildings information

Reference USA has info on 500,000 businesses in nyc from the past 5 years

Data on CUSP server

First steps:
* Look at last years work. Report and code.
* Compile list of datasets we have (size and formats)
* Quick viz of incoming datasets 

Need to get access to shell

compute.cusp.nyu.edu

For next time:
* look at business atlas
* look at last years stuff (https://github.com/gdobler/nycep/commits?author=ak4706)

##4/2
Discussed accessing data on shell

##4/7
For zbp -> just select small business for analysis

Maybe big businesses are doing fine but small businesses suffer or vise versa.
 
This is a precursor to reference usa

Are there areas of the city that trend similarly? need clustering

can also try to subdivide retail vs non retail

how did hurricane sandy effect small businesses and large in flood zones? were small businesses forced out?

for each time series: plot (z_it - zbar_i)/sde_i

clusterpackage scikitlearn: http://scikit-learn.org/stable/modules/clustering.html

do research to see why small businesses succeed or fail

what is a small business? how do small business owners define it

##4/9
Got reference usa data

security issues: 
* no copying data period
* when using github don’t hardcode paths

will have to make symbolic links from my directory to the secure data. structure like ln -s path data

begin time series analysis

##4/14
Sick

##4/16
use pandas to easily view rows of data

import pandas as pd

df = pd.read_csv(“Hist_Bus_2014.csv”)

df.head() #gives top 5 rows

df.head(x) # gives top 10 rows

list(df.columns) #names the columns

df.dtypes #types of data for each column

df.describe() #like summary in R

df1 = df[df[“INDFRM”] == 1] # creates new data frame where INDFRM equals 1

df2 = df[df[“INDFRM”] == 2]

# df1 is the data for small businesses (we think)

df[“INDFRM”].value_counts() # tells you how many of each value there are

df[“EMPSDT”].describe(percentiles = [.05,.25,.5,.75,.95]) #gives the value for each percentile input

pandas resource http://pandas.pydata.org/pandas-docs/version/0.15.2/10min.html

Kevin Sheppard http://www.kevinsheppard.com/images/0/09/Python_introduction.pdf 

for github (to make your changes shared):

navigate to nycem folder

git add .

git commit -m “message”

git push

to get other users’ changes:

git pull