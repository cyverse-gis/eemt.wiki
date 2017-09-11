# Rational

There are multiple sources of 1km (or less) grid climate data. Some data are observational, others are reconstructed. For the EEMT analyses we want to have a choice of which dataset from which to calculate EEMT, as well as to attempt ensemble modelling. 

We will use open data that we can either download on the fly, or hold in scratch.

# North American Data

## DAYMET

Daymet v2 was the first dataset which we used to develop our spatial models. This was partly because the data were relatively easy to obtain from the DAAC website.

Currently, we are using [Daymet v3](https://daymet.ornl.gov/).

## PRISM

[PRISM](http://www.prism.oregonstate.edu/)

# Global

## NASA NEX

## WorldClim

(WorldClim v2](http://worldclim.org/version2) and the associated [Bioclim](http://worldclim.org/bioclim)

## Chelsa

A new dataset is the [Chelsa Clim](http://chelsa-climate.org/downloads/)

# Other Satellite derived climate data

## DRI ClimateEngine

The [ClimateEngine](http://climateengine.org/) uses data from various sources, as well as Google EarthEngine. 

# Reconstructed Climate 

## CMIP

The [CMIP](http://cmip-pcmdi.llnl.gov/) uses both hindcasts and forecasts for climate out into the future. 

## PMIP

 The [PMIP3](https://pmip3.lsce.ipsl.fr/) data cover the last 12 kya of the Holocene. 


|Source|Spatial|Daily?|Monthly?|Averaged?|Observation Period|T-max|T-max|Precipitation|Vapor Pressure|Albedo|Linke|
|------|-------|------|--------|---------|------------------|-----|-----|-------------|--------------|------|-----|
|Daymet|1 km<sup>2</sup>|yes|yes|yes|1980-2016|
|Prism|800 m<sup>2</sup>|no|yes|yes|1980-2016|
|WorldClim2|30 arc sec(~1 km<sup>2</sup>)|no|no|yes|1970-2000|
|NEX|
|Chelsa|30 arc sec|no|no|yes|1979-2013|
|CMIP|30 - 300 arc sec|
|PMIP|

## Cloudiness

EarthEnv MODIS derived monthly cloudiness layer (Wilson and Jetz 2016)
  