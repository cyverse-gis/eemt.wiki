# Setting up an Atmosphere / Jetstream VM running Opal2 link to OpenTopography

We are going to launch a small (one core) VM, with a small `/scratch` space and two large attached volumes which hold the results data. This VM serves as a master for coordinating jobs running on Open Science Grid, jobs sent from OpenTopography, and user submitted jobs which target the same Makeflow job name and matching password.  

We utilize  Singularity to manage our GIS container dependencies.

To coordinate jobs to OpenTopography we use the [Opal-Toolkit](https://github.com/OpenTopography/Opal-Toolkit) upon which OpenTopography is built. 

## Create a new VM on CyVerse Atmosphere or XSEDE Jetstream

On CyVerse Atmosphere, [Centos 7.4](https://atmo.cyverse.org/application/images/1384) or [Centos 7.4](https://atmo.cyverse.org/application/images/1542) 

On XSEDE Jetstream, [Centos 7.6](https://use.jetstream-cloud.org/application/images/61) or [Centos 7.6](https://use.jetstream-cloud.org/application/images/241)

Select an instance size of "tiny" 1-core or "small" 2-core instance.

Create two large volumes (1-2 TB each) and mount the volumes to the running instance. These will likely show up as `/vol_b`, `/vol_c`, or `/vol_d`.

Update the instance

```
sudo yum -y update
```

Git clone this repository 

```
cd /srv
git clone https://github.com/cyverse-gis/eemt.git
```

# Bootstrapping VM

```
cd /srv
git clone http://github.com/cyverse-gis/eemt
cd /srv/eemt/opal2-vm
```
  
Run the file `bootstrap.sh`

Install Salt https://repo.saltstack.com/#rhel

```
sudo yum install https://repo.saltstack.com/py3/redhat/salt-py3-repo-latest.el7.noarch.rpm
sudo yum install salt-master
sudo yum install salt-minion
sudo yum install salt-ssh
sudo yum install salt-syndic
sudo yum install salt-cloud
sudo yum install salt-api
```
  
```
./bootstrap.sh
```

Create a file under the `eemt` account with the current MakeFlow password:

```
~eemt/.eemt-makeflow-password
```

### Set Opal2 to the new IP

Make sure to update the `opal2-vm/salt/opal2/opal.properties` file.

## Restarting Apache 
If you have to reboot the VM, you might need to restart Apache (as the `eemt` user)

```
/srv/tomcat/bin/catalina.sh start
```

# Install Singularity

Featured images on Atmosphere and Jetstream now have an `EZ` installation feature. See [CyVerse Learning Center](https://cyverse-ez-quickstart.readthedocs-hosted.com/en/latest/#ez-install-singularity) for details.

To install Singularity type:

```
ezs
```

Alternately, you can install Singularity yourself. [Singularity 2.6 install instructions]([Singularity install instructions](http://singularity.lbl.gov/install-linux))

Build Singularity from source (as `root`): 

```
yum install squashfs-tools

cd /opt
git clone https://github.com/sylabs/singularity.git
cd singularity
git fetch --all
git checkout 2.6.0
./autogen.sh
./configure --prefix=/usr/local
make
make install
```

If you get an error about `sudo` see: https://singularity.lbl.gov/faq#error-running-singularity-with-sudo 

#### Downloading Singularity images

Create a directory for downloading a pre-built Singularity image:

```
cd /opt
sudo mkdir singularity_imgs
cd singularity_imgs
```

Download the latest Singularity image:

```
singularity pull shub://cyverse-gis/eemt:master
```

#### Build Singularity container locally:

```
cd /srv/software/eemt/singularity
sudo singularity build osgeo-singularity.simg /srv/software/eemt/singularity/Singularity 
```

Test your Singularity installation

```
singularity exec --home $PWD:/srv --pwd /srv --contain --ipc --pid /srv/software/eemt/singularity/Singularity.simg echo "Hello World"
```

# Update Dependencies (troubleshooting)

### Update `git`

```
sudo yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel
sudo yum install  gcc perl-ExtUtils-MakeMaker
```

Remove old `git`

```
sudo yum remove git
```

Install latest `git`

```
cd /usr/src
sudo wget https://www.kernel.org/pub/software/scm/git/git-2.9.4.tar.gz
sudo tar xzf  git-2.9.4.tar.gz
```

```
cd git-2.9.4
sudo make prefix=/usr/local/git all
sudo make prefix=/usr/local/git install
```

```
echo "export PATH=$PATH:/usr/local/git/bin" >> /etc/bashrc
source /etc/bashrc
```

Check `git` version

```
git --version
```
