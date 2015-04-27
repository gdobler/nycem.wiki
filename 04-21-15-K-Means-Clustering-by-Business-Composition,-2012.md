The following plots consider the composition of business types across each New York City zip code using data from Zip Code Business Patterns 2012. Business employment data from each zip code was parsed by counts of small, medium, and large businesses with 0-49, 50-249, and 249+ employees, respectively. These counts were again normalized by the total number of establishments in each zip code to determine the composition of business types within in each zip, each with a combined total of 1.

Using an unsupervised learning tool, k-means clustering, the zip codes are clustered according to feature similarities. The unique attribute is zip code and the features considered were the percentage of small, medium, and large businesses within each zip code. Lastly, no spatial constraints were enforced during processing.

![](https://github.com/gdobler/nycem/blob/master/images/zbp%2Bcluster4%2B2012%2Bchoro.png)

As seen in the first trial of four clusters, even with no spatial constraints there are groups of geographically proximate zip codes belonging to the same cluster. This occurrence lends support to the notion that similar business compositions appear in similar neighborhoods, or at least those that share borders and (likely) patrons.

![](https://github.com/gdobler/nycem/blob/master/images/zbp%2Bcluster6%2B2012%2Bchoro.png)

A second plot with six clusters appears favorable as many of the larger clusters, such as Upper Manhattan and Southern Brooklyn, become differentiated according to smaller variations in composition. These variations between the four and six-means clusters could be analyzed further to determine why singular zip codes exhibit varied features amidst a larger cluster.

Update: The legends have been updated to reflect the centroid of each cluster. It is important to note that these centroids are not contained within the data set but are instead the mean of the features within the cluster. As such, the centroid of each cluster provides a profile that is the average of the cluster's business compositions.