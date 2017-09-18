# Background

Running the largest and most intensitve jobs with the `eemt` workflow requires HPC. Here we are using XSEDE's Comet, located at SDSC, and the OpenScienceGrid (OSG).

# XSEDE

Register for [XSEDE](https://portal.xsede.org) account and set up [Single sign on](https://portal.xsede.org/web/xup/single-sign-on-hub)

Request an allocation on [Comet](https://portal.xsede.org/sdsc-comet) and/or [OpenScienceGrid](https://www.opensciencegrid.org/)

Set up [DUO](https://portal.xsede.org/mfa)

## XSEDE Single Sign on Hub

[XSEDE Single Sign on Hub](https://portal.xsede.org/single-sign-on-hub) 

```
ssh -l ${USER} login.xsede.org
```

Comet Login
```
gsissh comet.sdsc.xsede.org
```

OSG Login
```
 gsissh submit-1.osg.xsede.org
```


## Comet Login

[Comet manual](http://www.sdsc.edu/support/user_guides/comet.html)

```
ssh ${USER}@comet.sdsc.xsede.org
```

## OpenScienceGrid Login

[OSG manual](https://portal.xsede.org/OSG-User-Guide)

```
ssh ${USER}@submit-1.osg.xsede.org
```