There are a lot of options when creating contours. Different source data:

- SRTM
- 1 arc-second DEM (USGS)
- 1/3 arc-second DEM (USGS)
- 1/9 arc-second DEM (USGS) (not widely available)

And different methods (Esri, GDAl, R, Python, ect.)

I've decided to go with 1/3 arc-second DEMs (for now).

## Contours are frustrating

Let's take a look at some of the annoying artifacts. When trying to get contours from the USGS.

1. [The National Seamless geodatabase](http://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Contours/National/GDB/) is 117gb. 
2. When the data is finally downloaded and opened in your GIS program of choice you'll notice inconsistent contour intervals across 7.5 minute quads. See the image below for an example

![7 5-minute-contour-interval](https://user-images.githubusercontent.com/8335176/160476040-758a839a-c165-4fd7-8f53-6a4567a52785.png)

3. [Downloading 1-arc second grids of the USGS data ](http://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Contours/Shape/) doesn't help much. The example below shows disjointed lines at the 1-arc second boundaries.

![contours-egde](https://user-images.githubusercontent.com/8335176/160478049-85137c26-b0f7-4032-a742-f82d8ca96030.png)

Note, that these still exist from the National Seamless contours, granted, at a much smaller scale.

![contours-egde-2](https://user-images.githubusercontent.com/8335176/160478477-b51416ee-84b9-4b64-ac07-f7872765dcb8.png)

4. The only way to generate truly seamless contours is to merge DEM rasters and contour it once.

![dem-contours](https://user-images.githubusercontent.com/8335176/160479044-06807ecf-8672-43ab-b30e-c57519b8f2aa.png)
 
*Note: the last 3 images are of the same general area.*

## Seamless Contours

After many experiments we decided to generate contours by merging DEMs, then contouring. Here are the steps involved:

1. Query the National Map API to get DEMs in the AOI (format URL to point to current).
2. Use the URLs returned above to create a [`vrt`](https://gdal.org/drivers/raster/vrt.html) (GDAL virtual format).
3. `gdalwarp` to reproject to EPSG:4326 and change the datatype from real to integer.
4. `gdal_translate` to convert from meters to feet.
5. `gdal_contour` to generate 40 foot contours, save as a geopackage (21.5gb).
    * This produces a rather large file. A few reasons: includes a fid field. This is standard for most shapefiles and other spatial data.
    * The elevation field uses a real datatype. Since the generated contours are in 40ft increments this can be cast to an integer. (Probably even a small integer, but SQLite doesn't have that datatype). 
    * Lots, and lots, of vertices for each line!
6. `ogr2ogr` to remove the fid field, cast elevation to integer data type, and simplify. This file is 5 times smaller (4.7gb)!
    * Simplification will remove points within a distance (tolerance). The distance provided should be relative to the unit of measure in whatever coordinate reference system the data are projected.

The final file looks like the following (filtered to show 800ft contours so it actually renders). For those that are unaware, Nevada is very mountainous!

![contours-simplified-800ft](https://user-images.githubusercontent.com/8335176/160645986-bf781e82-147d-4c5d-963f-04e5cd4473e2.png)

Not quite finished. The next step is to create actual vector tiles of the contours. Before the tiling, there is one additional step we are considering. [Chaikin smoothing](https://smarx.com/posts/2020/08/chaikin-curves-a-beautifully-simple-algorithm/) ([and here](https://sighack.com/post/chaikin-curves), [here](https://sighack.com/post/chaikin-curves), [and here](http://www.idav.ucdavis.edu/education/CAGDNotes/Chaikins-Algorithm/Chaikins-Algorithm.html)). There doesn't appear to be a good CLI implementation to pipe into our workflow (yet). [PostGIS does provide an implementation](https://postgis.net/docs/ST_ChaikinSmoothing.html). I think we do, ultimately want to store/archive/use this data from a PostGIS database, it might be a good way to implement Chaikin smoothing. *Chaikin smoothing is probably unnecessary, however, even the USGS contour lines appear to be smoothed to some degree. [See here](http://www.qgistutorials.com/en/docs/3/working_with_terrain.html)*.