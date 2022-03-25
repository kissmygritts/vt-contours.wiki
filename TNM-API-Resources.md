## Links

- [https://apps.nationalmap.gov/help/documents/TNMAccessAPIDocumentation/TNMAccessAPIDocumentation.pdf](https://apps.nationalmap.gov/help/documents/TNMAccessAPIDocumentation/TNMAccessAPIDocumentation.pdf)

## Example Response

Below is an example response from The National Map API:

The request: `https://tnmaccess.nationalmap.gov/api/v1/products?bbox=-120.335,38.814,-119.775,39.293&datasets=National%20Elevation%20Dataset%20(NED)%201%20arc-second&prodExtents=1%20x%201%20degree`

```json
{
  "total": 7,
  "items": [
    {
      "title": "USGS 1 Arc Second n39w120 20210701",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "60e5e1dbd34e2a7685cf4d99",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/60e5e1dbd34e2a7685cf4d99",
      "vendorMetaUrl": "https://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Elevation/metadata/CA_YosemiteNP_2019_D19/CA_YosemiteNP_2019",
      "publicationDate": "2021-11-16",
      "lastUpdated": "2022-02-09T23:00:45.053-07:00",
      "dateCreated": "2021-07-07T11:18:19.236-06:00",
      "sizeInBytes": 51627824,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20210701.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20210701.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20210701.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -120.00166666698254,
        "maxX": -118.9983333336159,
        "minY": 37.998333332917866,
        "maxY": 39.00166666718383
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2022-02-10"
    },
    {
      "title": "USGS 1 Arc Second n39w120 20220206",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "6204aa1fd34ec05caca1d4c4",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/6204aa1fd34ec05caca1d4c4",
      "vendorMetaUrl": "https://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Elevation/metadata/CA_UpperSouthAmerican_Eldorado_2019_B19/CA_UpperSouthAmerican_Eldorado_2019",
      "publicationDate": "2022-02-06",
      "lastUpdated": "2022-02-09T23:01:37.057-07:00",
      "dateCreated": "2022-02-09T23:01:03.776-07:00",
      "sizeInBytes": 51544079,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20220206.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20220206.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20220206.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -120.00166666698256,
        "maxX": -118.99833333361589,
        "minY": 37.998333332917866,
        "maxY": 39.00166666718383
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2022-02-10"
    },
    {
      "title": "USGS 1 Arc Second n39w121 20220206",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "6204aa1ad34ec05caca1d4c2",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/6204aa1ad34ec05caca1d4c2",
      "vendorMetaUrl": "https://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Elevation/metadata/CA_UpperSouthAmerican_Eldorado_2019_B19/CA_UpperSouthAmerican_Eldorado_2019",
      "publicationDate": "2022-02-06",
      "lastUpdated": "2022-02-09T23:01:37.220-07:00",
      "dateCreated": "2022-02-09T23:00:58.632-07:00",
      "sizeInBytes": 56158635,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20220206.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20220206.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20220206.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -121.00166666678268,
        "maxX": -119.99833333341604,
        "minY": 37.998333332917866,
        "maxY": 39.00166666718383
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 Arc Second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2022-02-10"
    },
    {
      "title": "USGS 1 arc-second n39w120 1 x 1 degree",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "5df04edae4b02caea0f4fa41",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/5df04edae4b02caea0f4fa41",
      "vendorMetaUrl": "https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1_arc-second/geotiff/undefined/USGS_1_n39w120_20181114.xml",
      "publicationDate": "2018-11-14",
      "lastUpdated": "2021-11-30T23:05:23.363-07:00",
      "dateCreated": "2019-12-10T19:05:14.080-07:00",
      "sizeInBytes": 50472,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20181114.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20181114.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w120/USGS_1_n39w120_20181114.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -120.001666666983,
        "maxX": -118.998333333616,
        "minY": 37.9983333338172,
        "maxY": 39.0016666671838
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2021-12-01"
    },
    {
      "title": "USGS 1 arc-second n39w121 1 x 1 degree",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "5df04edae4b02caea0f4fa43",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/5df04edae4b02caea0f4fa43",
      "vendorMetaUrl": "https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1_arc-second/geotiff/CA_NoCAL_3DEP_Supp_Funding_2018_D18/USGS_1_n39w121_20200106.xml",
      "publicationDate": "2020-01-06",
      "lastUpdated": "2022-02-09T23:00:32.407-07:00",
      "dateCreated": "2019-12-10T19:05:14.205-07:00",
      "sizeInBytes": 56403977,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20200106.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20200106.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n39w121/USGS_1_n39w121_20200106.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -121.001666666783,
        "maxX": -119.998333333416,
        "minY": 37.9983333329179,
        "maxY": 39.0016666671838
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2022-02-10"
    },
    {
      "title": "USGS 1 arc-second n40w120 1 x 1 degree",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "5df04eeee4b02caea0f4faa5",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/5df04eeee4b02caea0f4faa5",
      "vendorMetaUrl": "https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1_arc-second/geotiff/CA_NoCAL_3DEP_Supp_Funding_2018_D18/USGS_1_n40w120_20200106.xml",
      "publicationDate": "2020-01-06",
      "lastUpdated": "2021-11-30T23:20:35.135-07:00",
      "dateCreated": "2019-12-10T19:05:34.051-07:00",
      "sizeInBytes": 49414836,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w120/USGS_1_n40w120_20200106.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w120/USGS_1_n40w120_20200106.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w120/USGS_1_n40w120_20200106.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -120.001666666983,
        "maxX": -118.998333333616,
        "minY": 38.9983333336173,
        "maxY": 40.001666666984
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2021-12-01"
    },
    {
      "title": "USGS 1 arc-second n40w121 1 x 1 degree",
      "moreInfo": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution. 3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer. Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada. 3DEP data are updated continually as new [...]",
      "sourceId": "5df04eeee4b02caea0f4faa7",
      "sourceName": "ScienceBase",
      "sourceOriginId": null,
      "sourceOriginName": "gda",
      "metaUrl": "https://www.sciencebase.gov/catalog/item/5df04eeee4b02caea0f4faa7",
      "vendorMetaUrl": "https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1_arc-second/geotiff/CA_NoCAL_3DEP_Supp_Funding_2018_D18/USGS_1_n40w121_20200106.xml",
      "publicationDate": "2020-01-06",
      "lastUpdated": "2021-11-30T23:20:35.308-07:00",
      "dateCreated": "2019-12-10T19:05:34.337-07:00",
      "sizeInBytes": 52268372,
      "extent": "1 x 1 degree",
      "format": "GeoTIFF",
      "downloadURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w121/USGS_1_n40w121_20200106.tif",
      "downloadURLRaster": null,
      "previewGraphicURL": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w121/USGS_1_n40w121_20200106.jpg",
      "downloadLazURL": null,
      "urls": {
        "TIFF": "https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/historical/n40w121/USGS_1_n40w121_20200106.tif"
      },
      "datasets": [],
      "boundingBox": {
        "minX": -121.001666666783,
        "maxX": -119.998333333416,
        "minY": 38.9983333336173,
        "maxY": 40.001666666984
      },
      "bestFitIndex": 0,
      "body": "This tile of the 3D Elevation Program (3DEP) seamless products is 1 arc-second resolution.  3DEP data serve as the elevation layer of The National Map, and provide basic elevation information for Earth science studies and mapping applications in the United States. Scientists and resource managers use 3DEP data for global change research, hydrologic modeling, resource monitoring, mapping and visualization, and many other applications. 3DEP data compose an elevation dataset that consists of seamless layers and a high resolution layer.  Each of these layers consists of the best available raster elevation data of the conterminous United States, Alaska, Hawaii, territorial islands, Mexico and Canada.  3DEP data are updated continually as new data become available. Seamless 3DEP data are derived from diverse source data that are processed to a common coordinate system and unit of vertical measure. These data are distributed in geographic coordinates in units of decimal degrees, and in conformance with the North American Datum of 1983 (NAD 83). All elevation values are in meters and, over the conterminous United States, are referenced to the North American Vertical Datum of 1988 (NAVD 88). The vertical reference will vary in other areas. Seamless 3DEP data are available nationally (except for Alaska) at resolutions of 1 arc-second (approximately 30 meters) and 1/3 arc-second (approximately 10 meters). In most of Alaska, only lower resolution source data are available. As a result, most seamless 3DEP data for Alaska are at 2 arc-second (approximately 60 meters) grid spacing. Part of Alaska is available at the 1 and 1/3 arc-second resolutions from interferometric synthetic aperture radar (ifsar) collections starting in 2010.  Plans are in place for collection of statewide ifsar in Alaska. All 3DEP products are public domain.",
      "processingUrl": "processingUrl",
      "modificationInfo": "2021-12-01"
    }
  ],
  "errors": [],
  "messages": [
    "Retrieved 7 item(s) Retrieved (1 through 50)"
  ],
  "sciencebaseQuery": "https://www.sciencebase.gov/catalog/items?filter=tagslq%3Dtags.scheme%3A%22The+National+Map+Product+Extent+Thesaurus%22+AND+%28tags.name%3A+%221+x+1+degree%22%29&filter=tagslq%3Dtags.scheme%3A%22The+National+Map+Collection+Thesaurus%22+AND+%28tags.name%3A+%22National+Elevation+Dataset+%28NED%29+1+arc-second%22%29&filter=spatialQuery%3D%7B%22wkt%22%3A%22POLYGON%28%28-120.335+38.814%2C-119.775+38.814%2C-119.775+39.293%2C-120.335+39.293%2C-120.335+38.814%29%29%22%2C%22relation%22%3A%22intersects%22%7D&max=50&offset=0&fields=id%2Ctitle%2Csummary%2Cbody%2Ctags%2CwebLinks%2Cdates%2Cspatial%2Cidentifiers&format=json&sort=title&order=asc",
  "filteredOut": 0
}
```