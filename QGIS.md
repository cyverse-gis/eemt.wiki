# Singularity

You can download and run QGIS or GRASS from Singularity Hub

```
singularity pull osgeo.simg shub://tyson-swetnam/osgeo-singularity
singularity exec osgeo.simg qgis
```

# Docker XFCE Desktop

You can also download and run a Linux Ubuntu 18.04 Docker container with everything built into it!

```
docker pull tswetnam/ubuntu18-xfce-osgeo:0.0.9
```

# Rendering output data

I wanted to create an animation of the outputs from the daily data.

In QGIS I loaded all of the `/global/daily/` 1 to 365 rasters.

I changed the color ramp to a pseudo-color shade. 

I then copied the style for the first raster and pasted them to the other 364 days.

Next, I opened the Python Console and used the code for [batch saving all rasters in a project](https://gis.stackexchange.com/questions/243397/batch-saving-multiple-layers-on-qgis)

```
myDir = '/vol_c/rendered/'
layers = iface.legendInterface().layers()
pipe = QgsRasterPipe()
for layer in layers:
   extent = layer.extent()
   width, height = layer.width(), layer.height()
   renderer = layer.renderer()
   provider=layer.dataProvider()
   crs = layer.crs().toWkt() 
   pipe.set(provider.clone())
   pipe.set(renderer.clone())
   file_writer = QgsRasterFileWriter(myDir + layer.name() + ".tif")
   file_writer.writeRaster(pipe,
                           width,
                           height,
                           extent,
                           layer.crs())
```

## ImageJ

ImageJ can handle large images, and [create animations](http://imagej.net/Save_as_animated_gif) from an image stack.

