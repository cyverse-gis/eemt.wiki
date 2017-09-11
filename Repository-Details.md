# Background

We ported the original HPC workflow into a containerized framework which uses [Singularity](http://singularity.lbl.gov/).

The container can be run as a master or worker from any location. The master container 'listens' for a report of availability from a worker container before starting a job.

# [eemt]()

Main repository holds all code, container documentation, and wiki style tutorials for installation and running jobs on local machines, high performance computing, and cloud.

Also contains in the wiki a background scientific description with details for the effective energy and mass transfer (eemt) equation ([Rasmussen et al. 2015]()), and the related [GRASS 7.2](https://grass.osgeo.org/) [r.sun](https://grass.osgeo.org/grass72/manuals/r.sun.html) distributed job information.

# [eemt-singularity](eemt-singularity/)

This is the repository with the [Singularity]() container for running jobs.

# [eemt-singularity-dev](eemt-singularity-dev/)

This is the repository with the container for running jobs by hand or on our own local cluster or hpc.

# [opal2-vm](opal2-vm/)

This is the repository with the instructions for hosting a virtual machine (VM) running Opal2.

The VM is used to master jobs from [OpenTopography.org](http://opentopography.org/), which also uses an Opal2 web service.
