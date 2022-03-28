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

