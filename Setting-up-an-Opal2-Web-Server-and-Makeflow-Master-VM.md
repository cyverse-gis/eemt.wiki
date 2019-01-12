# Set up an Atmosphere / Jetstream VM running Opal2 to link to OpenTopography

We are going to launch a small (one core) VM, with a large `/scratch` space, to serve as a master for jobs. 

We use Singularity to run the container, as well as an [Opal-Toolkit](https://github.com/OpenTopography/Opal-Toolkit), which coordinates the jobs from OpenTopography.

## Create a new VM on CyVerse Atmosphere or XSEDE Jetstream

On CyVerse Atmosphere, [Centos 6.8](https://atmo.cyverse.org/application/images/1384) 

On XSEDE Jetstream, [Centos 6.9](https://use.jetstream-cloud.org/application/images/61)

Select an instance size of "tiny" 1-core or "small" 2-core instance.

Create two large volumes (1-4 TB) and mount the volumes to the running instance. 

Bootstrap a new VM:

  - Base OS should be CentOS 6.8 or CentOS 7.4

### Create `admin` username

Use a unique name for your new `admin` account

```
sudo useradd -m -s /bin/bash <newadmin>

sudo usermod -aG users <newadmin>
```

change `<newadmin>` user password

```
sudo passwd <newadmin>
su <newadmin>
```
### Install Software 

Change the ownership of `/srv` and `/opt` to `<newadmin>:root` 

```
sudo chown <newadmin>:root /srv -R
sudo chown <newadmin>:root /opt -R
```
```
mkdir /srv/software
cd /srv/software
```

Git clone this repository to the space

```
cd /srv/software
git clone https://github.com/cyverse-gis/eemt
```

### Install Singularity

Featured images on Atmosphere and Jetstream now have an `EZ` installation feature. See [CyVerse Learning Center](https://cyverse-ez-quickstart.readthedocs-hosted.com/en/latest/#ez-install-singularity) for details.

To install Singularity type:

```
ezs
```

Alternately, you can install Singularity yourself. [Singularity 2.6 install instructions]([Singularity install instructions](http://singularity.lbl.gov/install-linux))

Mats created the [Singularity image](https://github.com/cyverse-gis/eemt/eemt-singularity-dev) using the `Singularity` file and a `.makefile` for the numerous dependencies. The container comes with CCTools, as well as GRASS, GDAL built from source. 

Build from source (as `root`): 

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

Build the Singularity container yourself:

```
cd /srv/software/eemt/singularity
sudo singularity build osgeo-singularity.simg /srv/software/eemt/singularity/Singularity 
```

Test your Singularity installation

```
singularity exec --home $PWD:/srv --pwd /srv --contain --ipc --pid /srv/software/eemt/singularity/Singularity.simg echo "Hello World"
```

## A web service for the VM (Java JDK, Opal2, Tomcat, Ant)

First, check to see if [Java JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/install/linux_jdk.html) is installed, before installing [Apache Ant](http://xmodulo.com/how-to-install-apache-ant-on-centos.html) and [Apache Tomcat](https://tomcat.apache.org/)

Our [CyVerse Atmosphere Centos v6.8](https://atmo.cyverse.org/application/images/1384) VM already has Java JDK v1.7 installed.

```
java --version
```

To update Java JDK (JS v1.7.0_141) to the most current (v1.8.192):

Java must be installed in system wide location, suggest using `/usr`
```
cd /srv/software
sudo wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "https://download.oracle.com/otn-pub/java/jdk/8u192-b12/750e1c8617c5452694857ad95c3ee230/jdk-8u192-linux-x64.tar.gz"
sudo tar xzf jdk-8u192-linux-x64.tar.gz
cd jdk1.8.0_192/
sudo alternatives --install /usr/bin/java java /srv/software/jdk1.8.0_192/bin/java 2
sudo alternatives --config java

cd ..
sudo rm -rf jdk-8u192-linux-x64.tar.gz
```

Installing Apache Ant (JS v1.9.6, current v1.10.5)

```
cd /srv/software
sudo wget http://mirrors.sonic.net/apache/ant/binaries/apache-ant-1.10.5-bin.tar.xz
sudo tar xfv /srv/software/apache-ant-1.10.5-bin.tar.xz
sudo rm -rf apache-ant-1.10.5-bin.tar.xz
```

Apache Tomcat (JS v6.0.44, current v8.5.37-deployer)

```
cd /srv/software
sudo wget https://archive.apache.org/dist/tomcat/tomcat-8/v8.5.37/bin/apache-tomcat-8.5.37.tar.gz
sudo tar xvzf apache-tomcat-8.5.37.tar.gz
sudo rm -rf apache-tomcat-8.5.37.tar.gz
```

```
cd /srv/software
sudo wget https://archive.apache.org/dist/tomcat/tomcat-8/v8.5.37/bin/apache-tomcat-8.5.37-deployer.tar.gz
sudo tar xvzf apache-tomcat-8.5.37-deployer.tar.gz
sudo rm -rf apache-tomcat-8.5.37-deployer.tar.gz
```

Opal2

```
cd /srv/software
sudo wget https://sourceforge.net/projects/opaltoolkit/files/opal2-core-java/2.5/opal-ws-2.5.tar.gz
sudo tar xvzf opal-ws-2.5.tar.gz
sudo rm -rf opal-ws-2.5.tar.gz
```

### Do the following as `newadmin`
  
Download the `eemt-opal2.git`

```
cd /srv/software
git clone https://github.com/tyson-swetnam/eemt-opal2.git
cd /srv/software/eemt-opal2
./reinstall-opal2.sh
```

append the `<newadmin>` user's `$HOME/.bashrc` file:

```
echo '## opal2 env settings' >>~/.bashrc
echo 'export JAVA_HOME=/srv/software/jdk1.8.0_192' >>~/.bashrc
echo 'export ANT_HOME=/srv/software/apache-ant-1.10.5' >>~/.bashrc
echo 'export CATALINA_HOME=/srv/software/apache-tomcat-8.5.37' >>~/.bashrc
echo 'export OPAL_HOME=/srv/software/opal-ws-2.5' >>~/.bashrc
echo 'export PATH=$ANT_HOME/bin:$JAVA_HOME/bin:$PATH' >>~/.bashrc
```

Log into private repo

```
cd /srv
git clone http://github.com/tyson-swetnam/eemt-opal2.git

```
  
  - Check out this git repo into /srv/sol-vm
  
  ```
  git status
  ```
  -  Run the file `bootstrap.sh`
  
  ```
  ./bootstrap.sh
  ```

### Start Apache Tomcat

```
cd /srv/apache-tomcat-8.5.37/bin/

./catalina.sh start
```
### Add EEMT services

To add the EEMT workflows to Opal2:

```
cd /srv/eemt-opal2
./eemtws.sh install
```

### Set Opal2 to the new IP

Make sure to update the `opal.properties`:

edit `/srv/eemt-opal2/src/opal2/opal.properties`

edit `apache-tomcat-6.0.44/webapps/opal2/WEB-INF/classes/opal.properties`

change the IP address to the VM: 

```
PUBLIC_IP=http://$(curl -s https://4.ifcfg.me/):8080
echo $PUBLIC_IP | sed -i '3s/.*/PUBLIC_IP/' /srv/eemt-opal2/src/opal2/opal.properties 
```

## Deleting old jobs after a designated period of time 

Create a file called `tmpwatch` in the `/etc/cron.d/` directory

```
0 3 * * *  root  tmpwatch 168 /vol_b/eemtws-jobs/ >/dev/null 2>&1
```

## Restarting Apache 
If you have to reboot the VM, you'll need to restart Apache

```
cd /srv/apache-tomcat-6.0.44/
./startup.sh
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
