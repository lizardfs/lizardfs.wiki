# [UNDER CONSTRUCTION]

# Configurations

You can find example configurations in LizardFS whitepaper:
http://lizardfs.com/wp-content/uploads/2014/04/LizardFS_whitepaper_2014.pdf

Important notes:
 - Master server works best on a dedicated machine, preferably with SSD drive
 - Several chunk servers can be run on the same machine as long as each one has it's dedicated disk
 - **NEVER EVER put a metalogger on the same machine as the master server, it's a terrible idea**
 - It is fine, however, to install a metalogger along with a chunk server
 - Increase your data safety by using shadow master servers


Simple example for the purposes of this guide:

| Quantity  | Resource        | IP Address       | Comment  |
| ----------|:--------------- |:----------------:|:---------|
| 1x        | master server   | 192.168.16.100   |          |
| 3x        | chunk server    | 192.168.16.10-12 |          |
| 1x        | shadow master   | 192.168.16.101   |          |
| 1x        | metalogger      | 192.168.16.10    | Coexists with chunk server 1 |
| ...       | clients         | 192.168.16.2*    |                              |

Follow steps below to run the desired configuration on your machines.

# Add LizardFS packages to your repository

Follow the instructions from http://lizardfs.com/download/

# Master server installation

* Install master server package:

 `$ apt-get install lizardfs-master` for Debian/Ubuntu

 `$ yum install lizardfs-master` for CentOS/RedHat


* Fill configuration files with appropriate values. It involves setting up:
 - mfsmaster.cfg file
    - Master config. Ref: `$ man mfsmaster.cfg`
 - mfsexports.cfg file
    - Mountpoint locations configuration. Ref: `$ man mfsexports.cfg`
 - empty metadata.mfs file
    - Needed to indicate that this is a fresh installation.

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

* Fill configuration files with appropriate values. It involves setting up:
 - mfschunkserver.cfg file
    - Chunk server config. Ref: `$ man mfschunkserver.cfg`
 - mfshdd.cfg file (Ref: `$ man mfshdd.cfg`)
    - Hard drive locations. Ref: `$man mfshdd.cfg`

 Sample configuration files can be found in /etc/mfs/*.dist

  By default, chunk server uses "mfsmaster" host as LizardFS master's address. It is advised to set
  it up in /etc/hosts file. For example configuration mentioned at the top, /etc/hosts should include this line:

  `192.168.16.100 mfsmaster`

  
