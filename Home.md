# Getting Started #
## Running Demo Application from Eclipse on Localhost ##
1. Unzip _sample_tiles.zip_ in the _sample-tiles_ folder, and note the absolute path to the tile folder
2. In Eclipse, Import _imMens (webapp)_ and _imMensPostgresConnector (tile-compute)_ as Existing Projects into Workspace
3. Install [Run-Jetty-Run](https://code.google.com/p/run-jetty-run/)
4. Open `ImmensServlet.java` in `src/servlet/`, in the method `public void init(ServletConfig config)`, edit the variable `tileBaseLocalURL` to be the path to the sample tile folder. This is to tell imMens where to look for pre-computed data tiles 
5. Run `ImmensServlet.java` using the Run As -> Run Jetty menu option with the following configurations:  
`Port: (default is 8080)`  
`Context: /imMens`  
`WebApp dir: WebContent`   
It is recommended to increase the Java heap size in the VM arguments under Run Configurations.
6. Load the web application at this URL: http://localhost:8080/imMens/

## Interactions Supported in the Demo Application ##
`brush`: move mouse  
`select`: single click  
`select a range or an area`: shift + click and drag  
`clear selection` : click on an empty area  
`zoom`: click on zoom controls  
`zoom in and center on a location`: double click on the location   
`pan`: drag  
`change the lower and upper bounds of color mapping`: drag the range slider's endpoints   
`toggle the scale of histograms and bar charts between linear and log-scale`: the “log-scale” checkbox


# Visualizing Your Own Dataset (in progress) #
The primary data reduction strategy used by imMens is binned aggregation. To use imMens on your own datasets, the first step is to define binning schemes for each of the dimensions of your data. See defining binning schemes for instructions.

## Data Tiles ##
To visualize your datasets using imMens, you will need to first compute data tiles. For a description of what a data tile is, refer to the [paper](http://vis.stanford.edu/files/2013-imMens-EuroVis.pdf). The _sample-tiles_ folder contains zipped precomputed data tiles for selected combinations of dimensions in two datasets: [4.5 million user checkins on Brightkite](http://snap.stanford.edu/data/loc-brightkite.html), and [123.6 million on-time performance records for domestic US flights](http://stat-computing.org/dataexpo/2009/). [details...]

If you want to compute data tiles on your own datasets, the _tile-compute_ folder provides sample Java program that computes data tiles from a PostgreSQL database. More instructions are available here: [precompute your own data tiles](https://github.com/uw-data/imMens/wiki/Precompute-Data-Tiles).


## Running imMens Web Application ##
Assuming you have precomputed data tiles stored at the server machine, start the imMens server (imMens.war) using Tomcat or Jetty. [details....]

## Developing with imMens ##
imMens tile-precompute and web application can be imported as existing projects into Eclipse IDE for Java EE developers. 