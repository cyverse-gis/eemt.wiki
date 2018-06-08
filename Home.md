# Background 

This workflow tool was originally developed by students of the [Applied Concepts in Cyberinfrastructure (ACIC)](https://pods.iplantcollaborative.org/wiki/display/ACIC/Input+from+End+User+%28Customer%29+for+product) in 2014 at the University of Arizona. The semester long project resulted in a parallel workflow tool run on the University's high performance computing (HPC) system. 

The project then received an Extreme Science and Engineering Discovery Environment ([XSEDE](https://www.xsede.org/)) Extended Collaborative Support (ECS) start-up allocation. The results of that effort were described in [Swetnam et al. (2016)](http://dl.acm.org/citation.cfm?id=2949573). The start-up allocation was followed by a research allocation on [SDSC Comet](http://www.sdsc.edu/support/user_guides/comet.html) and the [Open Science Grid](http://opensciencegrid.org/). A publically available tool using the workflow is deployed on [OpenTopography.org](https://opentopography.org). 

The newest workflow has been containerized and can now be run on local machines (laptops, desktops, clusters), cloud, or HPC/HTC using [Singularity](http://singularity.lbl.gov/).

## Sol

The student's called their solar radiation project Sol, and we continue to use that naming scheme here. The Sol program calculates daily and monthly global irradiation and hours of sun.

## EEMT

Effective Energy and Mass Transfer (EEMT) [Rasmussen et al. (2015)](https://www.researchgate.net/profile/Craig_Rasmussen/publication/276350418_Quantifying_Topographic_and_Vegetation_Effects_on_the_Transfer_of_Energy_and_Mass_to_the_Critical_Zone/links/5584588c08ae71f6ba8c4649.pdf)
is a representation of environmental energy and mass transfer doing work on the Earth's 'critical zone'. To learn more about the critical zone, visit the [NSF Critical Zone Observatories](http://criticalzone.org/national/).

[![Santa Ritas Global Insolation](https://i.ytimg.com/vi/BKCPsZBsytk/hqdefault.jpg)](https://youtu.be/BKCPsZBsytk "Santa Ritas Global Insolation")

###### Figure: Global insolation over 365 days calculated using GRASS r.sun.

# Contents

This Github repository consists of (1) an [Opal2](../opal2-vm) virtual machine deployment script for running jobs on the OpenTopography, (2) a [Singularity](../singularity) file which is hosted on [Singularity Hub](https://singularity-hub.org/), (3) [provisioning scripts](../provisioning) for running the workflow on [Jetstream](https://jetstream-cloud.org/) and the [Open Science Grid](http://opensciencegrid.org/), (4) scripts for running [solar radiation](../sol) [OSGEO](http://www.osgeo.org/) software stack a solar calculation only with [Makeflow](https://ccl.cse.nd.edu/software/makeflow/), and (5) an [EEMT](../eemt) calculation with Makeflow. 


## Workflow with Singularity

On a small VM or workstation.

Pull this repository:

```
git clone https://cyverse-gis/eemt
```

Start the master:

```
./eemt/sol/run-master eemt/sol/examples/mcn_10m.tif
```

Start the worker:

```
./eemt/sol/run-worker EEMT
```

## Run GRASS, QGIS, Saga-GIS GUI

Download the OSGEO GIS Singularity container to run locally.

```
singularity pull --name osgeo.simg shub://tyson-swetnam/osgeo-singularity
```

then

```
singularity exec osgeo.simg qgis
```

or

```
singularity exec shub://tyson-swetnam/osgeo-singularity qgis
```

## Climate Data

Climate data are available from numerous groups, e.g. [Daymet, WorldClim, Chelsa](https://github.com/cyverse-gis/eemt/wiki/Climate-Data)

## Opal2 Virtual Machine Setup

[Instructions](../wiki/Opal2-Setup)

## Running the scripts on University of Arizona HPC

[UA HPC Documentation](https://docs.hpc.arizona.edu/display/UAHPC/HPC+Documentation)

[Instructions](../wiki/Setting-up-University-of-Arizona-HPC)

## Running the scripts on XSEDE HPC

[Instructions](../wiki/Running-on-OSG-and-SDSC-Comet)

# License & Acknowledgments

All of the GIS software used by the scripts are open-source. Most are licensed under the GNU General Public License. 