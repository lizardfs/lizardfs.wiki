# Add LizardFS packages to your repository

Follow the instructions from http://lizardfs.com/download/

# Master server installation

* Install master server package:

 `$ apt-get install lizardfs-master` for Debian/Ubuntu

 `$ yum install lizardfs-master` for CentOS/RedHat


* Fill configuration files with appropriate values. It involves setting up:
 - mfsexports.cfg file
 - empty metadata.mfs file
 - mfsmaster.cfg file


 Sample configuration files can be found in /etc/mfs/*.dist

 In order to fill configuration files step by step, just run:

 `$ mfsmaster`

 and follow the instructions util you manage to initialize mfsmaster daemon properly.

 Explore configuration variables for master by looking into mfsmaster man pages:

 `$ man mfsmaster.cfg`

 `$ man mfsmaster`

* Seeing

  `[ OK ] mfsmaster daemon initialized properly`

means you have just started your first LizardFS master server!

