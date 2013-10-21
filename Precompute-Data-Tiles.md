Data tiles are multi-variate aggregation of data tables. For example, if you have a table inside your PostgreSQL database that records the amount of precipitation at different locations:

```
Table precipitation (
lat      double precision
lon      double precision
date     date
amount   double precision
)
```

Let's say we want to compute three-dimensional lat-lon-amount data tiles, we need to first define bins for each of the three dimensions.

```
lat      {binWidth: 2}
lon      {}
date     date
amount   double precision
)
```

examples here