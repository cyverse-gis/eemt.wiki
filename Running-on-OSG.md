# Background

Running the largest and most intensitve jobs with the `eemt` and `sol` workflow benefits from HTC/HPC. Here we are using the OpenScienceGrid (OSG) HTC.

## XSEDE Login

Register for [XSEDE](https://portal.xsede.org) account and set up [Single sign on](https://portal.xsede.org/web/xup/single-sign-on-hub)

Set up [DUO](https://portal.xsede.org/mfa)

[XSEDE Single Sign on Hub](https://portal.xsede.org/single-sign-on-hub) 

```
ssh -l ${USER} login.xsede.org
```

[OSG manual](https://portal.xsede.org/OSG-User-Guide)

OSG Login

```
 gsissh submit-1.osg.xsede.org
```

After you've logged into the system you can request jobs by [submitting a Condor](https://support.opensciencegrid.org/support/solutions/articles/5000633410-osg-connect-quickstart) job request.