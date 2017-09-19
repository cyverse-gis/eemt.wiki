# XSEDE ECSS priority list

- [x] Finish the Opal2 virtual machine for managing `r.sun` jobs "sol" on OpenTopography at SDSC Comet.

   - [ ] Establish a way OT can transition the tool to Gordon (their dedicated allocation space).
      - [ ] Contact Vishu

- [x] Stand up an Opal2 virtual machine on Jetstream (with a clone on CyVerse Atmosphere) for user specified DEMs managing `r.sun` jobs on University of Arizona Ocelote HPC.

- [x] Complete [Github Documentation](https://github.com/cyverse-gis/eemt/wiki/Opal2-Setup) for setting up new Opal2 Virtual Machines on Jetstream / Atmosphere.

   - [ ] includes build instructions
   - [ ] includes deployment instructions

- [x] [Github documentation](https://github.com/cyverse-gis/eemt/tree/master/singularity) for setting up Singularity .imgs to run workflow on XSEDE or UA HPC services.

   - [x] includes build instructions
   - [x] includes deployment instructions

- [ ] Secure .html page for running scripts (rather than Opal2 Dashboard).

# Tyson's priority list

- [ ] Integrate new climate variables for CONUS and Global coverage into the workflow:

Data:

   - [ ] [Chelsa Clim](http://chelsa-climate.org/downloads/)
   - [ ] [Daymet v3](https://daymet.ornl.gov/) - 
      * Data are in Jetstream VM and on CyVerse DataStore
   - [ ] [PRISM](http://www.prism.oregonstate.edu/)
      * Data are on CyVerse DataStore
   - [ ] [PMIP3](https://pmip3.lsce.ipsl.fr/)
      * Chelsa is deploying an upscaled version.
   - [ ] [NASA NEX](https://nex.nasa.gov/nex/projects/1356/)
      * NEX data are upscaled to 30 arc second for CONUS

Steps: 

   - [ ] rename files to same conventional naming format
   * add flag to EEMT workflow to allow user to select which climate variable they want
   * (OpenTopography) add error messaging if the user selects a climate dataset which is outside of their DEM
      * Provide OT with shape files so their system can check the DEM coordinates via their pages.

- [ ] Add [SoDa-Pro](http://www.soda-pro.com/web-services/atmosphere/esra-linke-turbidity-factor/more-info) Linke Turbidity (or MODIS Albedo) layers to `r.sun` workflow.

   * GRASS r.sun has default Linke turbidity values, which can be replaced with a Linke turbidity raster for any location and month. 

- [ ] Add real Albedo layers t `r.sun` workflow.

- [ ] Add Cloudiness factor to EEMT

- [ ] Update EEMT code to include new Climate data types. 

- [ ] Document all steps in in new CyVerse-GIS repository.

- [ ] Deploy a high resolution time step version of `r.sun` which saves the individual time steps 

   * accomplished by changing the `r.sun` run-master workflow to user GRASS 7's [`r.sun.hourly`](https://grass.osgeo.org/grass72/manuals/addons/r.sun.hourly.html) function 

- [ ] Deploy a version of `r.sun` which uses different solar constants and accounts for Earth precession and obliquity during the Pleistocene / Holocene period.

   * accomplished by changing the constant in the r.sun calculation 