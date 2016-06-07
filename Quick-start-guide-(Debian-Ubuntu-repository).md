# [UNDER CONSTRUCTION]

# Configurations

You can find example configurations in LizardFS whitepaper:
https://lizardfs.com/wp-content/uploads/2015/09/LizardFS_WhitePaper_Eng_v3.pdf

Important notes:
 - Master server works best on a dedicated machine, preferably with SSD drive
 - Chunk server works best with at least one dedicated disk
 - **Do not put a metalogger on the same machine as the master server, it doesn't make your metadata any safer. Metaloggers are completely optional, though ;)**
 - It is fine, however, to install a metalogger along with a chunk server
 - Increase your data safety by using shadow master servers


Simple example for the purposes of this guide:

| Quantity  | Resource        | IP Address       | Comment  |
| ----------|:--------------- |:----------------:|:---------|
| 1x        | master server   | 192.168.16.100   |          |
| 3x        | chunk server    | 192.168.16.10-12 |          |
| 1x        | shadow master   | 192.168.16.101   |          |
| 1x        | metalogger      | 192.168.16.10    | Coexists with chunk server 1 |
| 1x        | cgi server      | 192.168.16.11    | Coexists with chunk server 2 |
| ...       | clients         | 192.168.18.*     |          |

Follow steps below to run the desired configuration on your machines.

# Add LizardFS packages to your repository

Follow the instructions from http://lizardfs.com/download/  
  
**Important note:**  
In case you download LizardFS from official Debian/Ubuntu repository, be aware of the differences in paths and directory names:
* Configuration files directory is `/etc/lizardfs` instead of `/etc/mfs`
* Data directory is in `/var/lib/lizardfs` instead of `/var/lib/mfs`
* Sample master configuration files can be found in `/usr/share/doc/lizardfs-master/examples`
* Sample chunkserver configuration files can be found in `/usr/share/doc/lizardfs-chunkserver/examples`
* Sample metalogger configuration files can be found in `/usr/share/doc/lizardfs-metalogger/examples`  

# Master server installation

* Install master server package:

 `$ apt-get install lizardfs-master` for Debian/Ubuntu

 `$ yum install lizardfs-master` for CentOS/RedHat


* Fill configuration files with appropriate values.

 It involves setting up following configuration files in `/etc/mfs` directory:
 - mfsmaster.cfg file
    - Master config. Ref: `$ man mfsmaster.cfg`
 - mfsexports.cfg file
    - Mountpoint locations configuration. Ref: `$ man mfsexports.cfg`
 - mfsgoals.cfg file [optional]
    - Replication goals configuration file. Ref: `$ man mfsgoals.cfg`
 - mfstopology.cfg file [optional]
    - LizardFS network topology definitions. Ref: `$ man mfstopology.cfg`

 Sample configuration files can be found in `/etc/mfs/*.dist`

* Prepare data directory `/var/lib/mfs` 

 Create empty metadata.mfs file.

  `$ cp /var/lib/mfs/metadata.mfs.empty /var/lib/mfs/metadata.mfs`

 Data directory will contain all changelogs and metadata files of your installation.

* Example configuration

  In our example configuration, mfsmaster.cfg can remain untouched.

  In order to let clients from IP range 192.168.18.* read and write to our installation,
  add this line to mfsexports.cfg:

   `192.168.18.0/24    /    rw,alldirs,maproot=0`

* In order to use lizardfs-master as a service (recommended), do either:
  * edit /etc/default/lizardfs-master file and set:  
     `LIZARDFSMASTER_ENABLE=true`  

   **OR**
   
  * In case your system distribution uses systemd, run command:  
     `$ systemctl enable lizardfs-master`

* Now you can launch LizardFS master daemon:

   `$ service lizardfs-master start`

* Seeing

   `[ OK ] mfsmaster daemon initialized properly`

  means you have launched your first instance of LizardFS master server!

*  Explore master's capabilities by looking into mfsmaster man pages:

   `$ man mfsmaster`

# Chunk server installation

* Install chunk server package:

 `$ apt-get install lizardfs-chunkserver` for Debian/Ubuntu

 `$ yum install lizardfs-chunkserver` for CentOS/RedHat

* Fill configuration files with appropriate values.

 It involves setting up following configuration files in `/etc/mfs` directory:
 - mfschunkserver.cfg file
    - Chunk server config. Ref: `$ man mfschunkserver.cfg`
 - mfshdd.cfg file
    - Hard drive locations. Ref: `$ man mfshdd.cfg`

 Sample configuration files can be found in `/etc/mfs/*.dist`

  By default, chunk server uses "mfsmaster" host as LizardFS master's address. It is advised to set
  it up in `/etc/hosts` file. For example configuration mentioned at the top, `/etc/hosts` should include this line:

  `192.168.16.100 mfsmaster`

  mfshdd.cfg file is needed to indicate mountpoints of hard drives for your chunkserver.
  Assuming that there are 2 disks mounted at `/mnt/chunk1` and `/mnt/chunk2` locations,
  your mfshdd.cfg file should look like this:

  ```
  /mnt/chunk1
  /mnt/chunk2
  ```

  Remember that chunk servers are run as user **mfs**, so directories above need appropriate permissions:  
  (chunk servers run as user **lizardfs** if downloaded from official Debian/Ubuntu repository)
  ```
  $ chown -R mfs:mfs /mnt/chunk1
  $ chown -R mfs:mfs /mnt/chunk2
  ```

* Allow chunk server to be run as a service

  * It can be achieved by editing `/etc/default/lizardfs-chunkserver` file:  
     `LIZARDFSCHUNKSERVER_ENABLE=true`

   **OR**
   
  * In case your system distribution uses systemd, run command:  
     `$ systemctl enable lizardfs-chunkserver`  

* Type

  `$ service lizardfs-chunkserver start`

  and congratulate yourself on launching your first LizardFS chunk server.

# Shadow master installation

* Follow steps for installing master server.

* Add mfsmaster entry to `/etc/hosts`, as in chunkserver steps.

* Add this line to master's config (mfsmaster.cfg):

  `PERSONALITY=shadow`

* Run master service.

  You now possess a shadow master server which makes your data much safer,
  ie. all data files from master server are also saved by shadow master.

# Metalogger installation

* Install metalogger package:

 `$ apt-get install lizardfs-metalogger` for Debian/Ubuntu

 `$ yum install lizardfs-metalogger` for CentOS/RedHat

* Fill configuration files with appropriate values.
  It involves setting up following configuration file in `/etc/mfs` directory:
 - mfsmetalogger.cfg file
    - Metalogger config. Ref: `$ man mfsmetalogger.cfg`

 Sample configuration files can be found in `/etc/mfs/*.dist`

 For our example configuration, mfsmetalogger.cfg may remain unchanged.

* Add mfsmaster entry to `/etc/hosts`, as in chunkserver steps.

* Allow metalogger to be run as service  

  * It can be achieved by editing `/etc/default/lizardfs-metalogger` file:  
     `LIZARDFSMETALOGGER_ENABLE=true`

   **OR**
   
  * In case your system distribution uses systemd, run command:  
     `$ systemctl enable lizardfs-metalogger`  

* Run your metalogger

  `$ service lizardfs-metalogger start`

# Cgi server installation

 Cgi server offers Web-based GUI that presents LizardFS status and various statistics.

* Install cgi-server package:

 `$ apt-get install lizardfs-cgiserv` for Debian/Ubuntu

 `$ yum install lizardfs-cgiserv` for CentOS/RedHat

* Set mfsmaster host in `/etc/hosts` file. For our example configuration it would be:

  `192.168.16.100 mfsmaster`

* Allow cgi-server to be run as service  

  * It can be done by editing `/etc/default/lizardfs-cgiserv` file:  
     `LIZARDFSCGISERV_ENABLE=true`

   **OR**
   
  * In case your system distribution uses systemd, run command:  
     `$ systemctl enable lizardfs-cgiserv`  

* Run your cgi-server

  `service lizardfs-cgiserv start`

* Web interface is now available.

  Assuming that lizardfs-cgiserv is installed on machine `192.168.10.11`, you can access LizardFS panel at `http://192.168.10.11:9425/mfs.cgi?masterhost=mfsmaster`

# Connecting clients to LizardFS installation

 The most exciting part of this tutorial - you will finally be able to store files on your installation!

* Install client package:

 `$ apt-get install lizardfs-client` for Debian/Ubuntu

 `$ yum install lizardfs-client` for CentOS/RedHat

* Set mfsmaster host in `/etc/hosts` file. For our example configuration it would be:

  `192.168.16.100 mfsmaster`

* Create a mountpoint:
  ```
  $ mkdir /mnt/lizardfs
  $ mfsmount /mnt/lizardfs
   ```

* That's it.

 You can now store your files on your brand new installation.

 See `man mfsmount` or `mfsmount -h` for more advanced mount options.

# Command line administration

* Install administration tools package:

 `$ apt-get install lizardfs-adm` for Debian/Ubuntu

 `$ yum install lizardfs-adm` for CentOS/RedHat

* See variety of options by running those commands:

 `$ man lizardfs-admin` or `$ lizardfs-admin -h`
