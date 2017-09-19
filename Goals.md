# XSEDE ECSS priority list

- [ ] Finish the Opal2 virtual machine for managing `r.sun` jobs "sol" on OpenTopography at SDSC Comet.

   - [ ] Establish a way OT can transition the tool to Gordon (their dedicated allocation space).
      - [ ] Contact Vishu

- [ ] Stand up an Opal2 virtual machine on Jetstream (with a clone on CyVerse Atmosphere) for user specified DEMs managing `r.sun` jobs on University of Arizona Ocelote HPC.

- [ ] Complete [Github Documentation](https://github.com/cyverse-gis/eemt/wiki/Opal2-Setup) for setting up new Opal2 Virtual Machines on Jetstream / Atmosphere.

   - [ ] includes build instructions
   - [ ] includes deployment instructions

- [ ] [Github documentation](https://github.com/cyverse-gis/eemt/tree/master/singularity) for setting up Singularity .imgs to run workflow on XSEDE or UA HPC services.

   - [ ] includes build instructions
   - [ ] includes deployment instructions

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

   -[ ] rename files to same conventional naming format
   * add flag to EEMT workflow to allow user to select which climate variable they want
   * (OpenTopography) add error messaging if the user selects a climate dataset which is outside of their DEM
      * Provide OT with shape files so their system can check the DEM coordinates via their pages.

2. Add [SoDa-Pro](http://www.soda-pro.com/web-services/atmosphere/esra-linke-turbidity-factor/more-info) Linke Turbidity (or MODIS Albedo) layers to workflow.

   * GRASS r.sun has default Linke turbidity values, which can be replaced with a Linke turbidity raster for any location and month. 

3. Update EEMT code to include new Climate data types. 

4. Document all steps in in new CyVerse-GIS repository.