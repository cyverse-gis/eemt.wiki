# XSEDE ECSS priority list

1. Finish the Opal2 virtual machine for managing `r.sun` jobs "Sol" on OpenTopography at SDSC Comet.
   * Establish a way that OT can transition the tool to Gordon (their dedicated allocation space) in the future.

2. Stand up an Opal2 virtual machine on Jetstream (with a clone on CyVerse Atmosphere) for user specified DEMs managing `r.sun` jobs on University of Arizona Ocelote HPC.

3. Complete [Github Documentation](https://github.com/tyson-swetnam/sol-vm) for setting up new Opal2 Virtual Machines on Jetstream / Atmosphere.

   * includes build instructions
   * includes deployment instructions

4. Complete [Github documentation](https://github.com/tyson-swetnam/eemt-singularity-dev) for setting up Singularity .imgs to run workflow on XSEDE or UA HPC services.

   * includes build instructions
   * includes deployment instructions

5. Secure .html page for running scripts (rather than Opal2 Dashboard).

# Tyson's priority list

1. Update the EEMT input data sets on `oasis` to latest versions:
   * [Daymet v3](https://daymet.ornl.gov/) - 
      * Data are in Jetstream VM and on CyVerse DataStore
   * [PRISM](http://www.prism.oregonstate.edu/)
      * Data are on CyVerse DataStore
   * [PMIP3](https://pmip3.lsce.ipsl.fr/)
      *
   * [Chelsa Clim](http://chelsa-climate.org/downloads/)
      *
   * [NASA NEX](https://nex.nasa.gov/nex/projects/1356/)

2. Add [SoDa-Pro](http://www.soda-pro.com/web-services/atmosphere/esra-linke-turbidity-factor/more-info) Linke Turbidity (or MODIS Albedo) layers to workflow.

GRASS r.sun has default Linke turbidity values, which can be replaced with a Linke turbidity raster
   
   * 


3. Update EEMT code to include new input data types. 

4. Document all steps in [Github Repo]()
