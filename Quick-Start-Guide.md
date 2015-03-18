# [UNDER CONSTRUCTION]

# Example configurations

You can find example configurations in LizardFS official whitepaper:

http://lizardfs.com/wp-content/uploads/2014/04/LizardFS_whitepaper_2014.pdf

# Add LizardFS packages to your repository

Follow the instructions from http://lizardfs.com/download/

# Master server installation

* Install master server package:

 `$ apt-get install lizardfs-master` for Debian/Ubuntu

 `$ yum install lizardfs-master` for CentOS/RedHat


* Fill configuration files with appropriate values. It involves setting up:
 - mfsexports.cfg file (Ref: `$ man mfsexports.cfg`)
 - mfsmaster.cfg file (Ref: `$ man mfsmaster.cfg`)
 - empty metadata.mfs file

 Sample configuration files can be found in /etc/mfs/*.dist

 In order to fill configuration files step by step, just run:

 `$ mfsmaster`

 and follow the instructions util you manage to initialize mfsmaster daemon properly.

* Seeing

  `[ OK ] mfsmaster daemon initialized properly`

  means you have launched your first instance of LizardFS master server!

  You can now stop master server by typing

  `$ mfsmaster stop`


* In order to use lizardfs-master as a service, edit /etc/default/lizardfs-master file and set

  `LIZARDFSMASTER_ENABLE=true`

   After this operation, you can launch LizardFS master daemon:

   `$ service lizardfs-master start`

*  Explore master's capabilities by looking into mfsmaster man pages:

   `$ man mfsmaster`

# Chunk server installation

* Install chunk server package:

 `$ apt-get install lizardfs-chunkserver` for Debian/Ubuntu

 `$ yum install lizardfs-chunkserver` for CentOS/RedHat

* to be continued...

