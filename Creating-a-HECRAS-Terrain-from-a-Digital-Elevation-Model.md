In this tutorial we will format a Digital Elevation Model (DEM) and import it into HECRAS to create a HECRAS terrain.

Elevation data can be obtained at https://apps.nationalmap.gov/downloader/#/

We will use the USGS 1m DEM that covers Maramec Spring State Park. The download link can be found at: https://www.sciencebase.gov/catalog/item/5eacffcf82cefae35a25205b

### Editing the DEM
Once we have downloaded the DEM we will create a new QGIS project and add the DEM to the project. Our project should look like this:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P2.PNG)

Next, we will zoom into our area of interest (AOI). We will create a new vector layer and make it a polygon shapefile with the same projection as our DEM (UTM15N). The vector layer will be called Extraction Mask and should look like this:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P3.PNG)

Once the vector layer is added we will edit it and create a polygon that covers our AOI. The editing step and results should look like the next two images:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P4.PNG)
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P5.PNG)

Once the Extraction Mask is created we will save it. Then we will select "Clip Raster by Mask" from the "Raster" dropdown menu under "Extraction" and select the parameters shown in the image:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P6.PNG)

The result of the clipping process should look like this:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P7.PNG)

Once the DEM is formatted the way we want it, we will save it as "MaramecSpringPark.tif" through the export options found by right-clicking the "Clipped" raster layer. The DEM is now ready to be used in HECRAS for a terrain.

### Creating the RAS Terrain
We now will open our HEC-RAS project and go to RASMapper. We will right-click on Terrains and select "Create a New RAS Terrain."
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P9.PNG)

We can select our DEM by clicking the "+" button. The Terrain creation dialogue box should look like this:
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P10.PNG)

Once the terrain creation is complete you can zoom in on the spring. Note the water surface is represented by long triangles. The underlying bathymetry is not currently represented in our DEM so we will need to create it in another tutorial.
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P12.PNG)
![](https://github.com/holmesrr/TutorialQGIS/blob/main/Photos/T1%20P13.PNG)
