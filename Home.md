# Background 
Effective Energy and Mass Transfer (EEMT) is a representation of environmental energy and mass transfer doing work on the Earth's 'critical zone'. To learn more about the critical zone, visit the [NSF Critical Zone Observatories](http://criticalzone.org/national/).

EEMT was reported in
[Rasmussen et al. (2015)](https://www.researchgate.net/profile/Craig_Rasmussen/publication/276350418_Quantifying_Topographic_and_Vegetation_Effects_on_the_Transfer_of_Energy_and_Mass_to_the_Critical_Zone/links/5584588c08ae71f6ba8c4649.pdf); the first HPC workflow was described in [Swetnam et al. (2016)](http://dl.acm.org/citation.cfm?id=2949573).

The new workflow has been ported from only high performance computing (HPC) to now run on local machines, hpc, or cloud by using containerization software.

The workflow was created by researchers at the University of Arizona, and Extended Collaborative Support (ECS) from Extreme Science and Engineering Discovery Environment ([XSEDE](https://www.xsede.org/)).

[![Santa Ritas Global Insolation](https://i.ytimg.com/vi/BKCPsZBsytk/hqdefault.jpg)](https://youtu.be/BKCPsZBsytk "Santa Ritas Global Insolation")

###### Figure: Global insolation over 365 days calculated using GRASS r.sun.

This repository consists of (1) an Opal2 virtual machine deployment script for setting up a master VM for running jobs over OpenTopography, (2) a [Singularity](https://singularity-hub.org/) container for running the [OSGEO](http://www.osgeo.org/) software stack, (3) a solar calculation only with [Makeflow](https://ccl.cse.nd.edu/software/makeflow/), and (4) an EEMT calculation with Makeflow. 

# Contents

## Workflow with Singularity

Download the Singularity container

## Climate Data

Climate data are available from numerous groups, e.g. [Daymet, WorldClim, Chelsa](https://github.com/cyverse-gis/eemt/wiki/Climate-Data)

## Development Goals

Host Singularity container on Singularity-Hub for reuse. 

## Opal2 Virtual Machine Setup

## Running the scripts on University of Arizona HPC

## Running the scripts on XSEDE HPC

# License & Acknowledgments
All of the GIS software used by the scripts are open-source. Most are licensed under the GNU General Public License. 