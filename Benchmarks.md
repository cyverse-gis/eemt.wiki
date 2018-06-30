# r.sun.mp

Single raster computations on various node sizes and time steps.

|Platform|Number Cores|Raster Size (Mb)|Time Step|Time (minutes)|
|--------|------------|----------------|---------|--------------|
|CyVerse Atmo|4|27|0.5| |
|CyVerse Atmo|4|27|0.05| |
|CyVerse Atmo|16|27|0.5| |
|CyVerse Atmo|16|496|0.05|1489|
|CyVerse Atmo|16|496|0.5|198|
|Jetstream|44|496|0.05||
|Jetstream|44|2000|0.5|630|

Sol workflow with Makeflow for 365 daily rasters. 

|Platform|Number of Workers|Number Cores|Raster Size (Mb)|Time Step|Time (minutes)|
|--------|-----------------|------------|----------------|---------|--------------|
|CyVerse VM|4|16|1.3|0.05| |
|CyVerse VM|4|16|1.3|0.5|53| 
|Jetstream|11|44|1.3|0.05| |
|Jetstream|11|44|1.3|0.5|19|
|OSG|40-80|160-320(4x)|1.3|0.5|107|
|OSG|XX|4|1|0.05| | 
|OSG|XX|4|1|0.5||
|CyVerse Atmo|4|16|27|0.5||
|Jetstream|11|44|27|0.5||
|OSG|40-80|160-320(4x)|27|0.5|179-274|
