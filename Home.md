# Getting Started #
The primary data reduction strategy used by imMens is binned aggregation. To use imMens visualize your own datasets, the first step is to define binning schemes for each of the dimensions of your data. See defining binning schemes for instructions.

## Data Tiles ##
To visualize your datasets using imMens, you will need to first compute data tiles. For a description of what a data tile is, refer to the [paper](http://vis.stanford.edu/files/2013-imMens-EuroVis.pdf). The _sample-tiles_ folder contains zipped precomputed data tiles for selected combinations of dimensions in two datasets: [4.5 million user checkins on Brightkite](http://snap.stanford.edu/data/loc-brightkite.html), and [123.6 million on-time performance records for domestic US flights](http://stat-computing.org/dataexpo/2009/). [details...]

If you want to compute data tiles on your own datasets, the _tile-compute_ folder provides sample Java program that computes data tiles from a PostgreSQL database. More instructions are available here: [precompute your own data tiles](https://github.com/uw-data/imMens/wiki/Precompute-Data-Tiles).


## Running imMens Web Application ##
Assuming you have precomputed data tiles stored at the server machine, start the imMens server (imMens.war) using Tomcat or Jetty. [details....]

## Developing with imMens ##
imMens tile-precompute and web application can be imported as existing projects into Eclipse IDE for Java EE developers. 