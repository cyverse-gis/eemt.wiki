# Background 
Effective Energy and Mass Transfer (EEMT) is a representation of environmental energy and mass transfer doing work on the Earth's 'critical zone'. To learn more about the critical zone, visit the [NSF Critical Zone Observatories](http://criticalzone.org/national/).

EEMT was reported in
[Rasmussen et al. (2015)](https://www.researchgate.net/profile/Craig_Rasmussen/publication/276350418_Quantifying_Topographic_and_Vegetation_Effects_on_the_Transfer_of_Energy_and_Mass_to_the_Critical_Zone/links/5584588c08ae71f6ba8c4649.pdf); the first HPC workflow was described in [Swetnam et al. (2016)](http://dl.acm.org/citation.cfm?id=2949573).

The new workflow has been ported from only high performance computing (HPC) to now run on local machines, hpc, or cloud by using containerization software.

The workflow was created by researchers at the University of Arizona, and Extended Collaborative Support (ECS) from Extreme Science and Engineering Discovery Environment ([XSEDE](https://www.xsede.org/)).

[![Santa Ritas Global Insolation](https://i.ytimg.com/vi/BKCPsZBsytk/hqdefault.jpg)](https://youtu.be/BKCPsZBsytk "Santa Ritas Global Insolation")

###### Figure: Global insolation over 365 days calculated using GRASS r.sun.

This repository consists of (1) a Singularity container build for running jobs on OpenTopography.org, (2) a Singularity container with scripts for creating different EEMT models at varying spatial and temporal scales, and (2) an Opal2 virtual machine deployment script for setting up a master VM for running jobs over OpenTopography. 

All of the GIS software used by the scripts are open-source. Most are licensed under the GNU General Public License. 