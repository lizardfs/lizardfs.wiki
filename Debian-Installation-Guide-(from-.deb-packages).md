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

# Required packages

* List of packages required to complete this guide (version _3.10.0_amd64 as an example):  

 ```
 lizardfs-common_3.10.0_amd64.deb
 lizardfs-master_3.10.0_amd64.deb
 lizardfs-metalogger_3.10.0_amd64.deb
 lizardfs-chunkserver_3.10.0_amd64.deb
 lizardfs-cgi_3.10.0_amd64.deb
 lizardfs-cgiserv_3.10.0_amd64.deb
 lizardfs-client_3.10.0_amd64.deb
 lizardfs-adm_3.10.0_amd64.deb
 ```

# Master server installation

* Install lizardfs-common package first as it is required by master:

 `$ dpkg -i lizardfs-common_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

* Install master server package:

 `$ dpkg -i lizardfs-master_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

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

  Creating empty metadata file can be achieved with this command:

  `$ cp /var/lib/mfs/metadata.mfs.empty /var/lib/mfs/metadata.mfs`

* In order to use lizardfs-master as a service (recommended), edit /etc/default/lizardfs-master file and set

  `LIZARDFSMASTER_ENABLE=true`

   After this operation, you can launch LizardFS master daemon:

    `$ service lizardfs-master start`

* Now your first instance of LizardFS master server should be successfully launched!

*  Explore master's capabilities by looking into mfsmaster man pages:

   `$ man mfsmaster`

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

 `$ dpkg -i lizardfs-metalogger_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

* Fill configuration files with appropriate values.
  It involves setting up following configuration file in `/etc/mfs` directory:
 - mfsmetalogger.cfg file
    - Metalogger config. Ref: `$ man mfsmetalogger.cfg`

 Sample configuration files can be found in `/etc/mfs/*.dist`

 For our example configuration, mfsmetalogger.cfg may remain unchanged.

* Add mfsmaster entry to `/etc/hosts`, as in chunkserver steps.

* Allow metalogger to be run as service by editing `/etc/default/lizardfs-metalogger` file:

  `LIZARDFSMETALOGGER_ENABLE=true`

* Run your metalogger

  `$ service lizardfs-metalogger start`

# Chunk server installation

* Install chunk server package:

 `$ dpkg -i lizardfs-chunkserver_*.deb`  

 if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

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
  Assuming that there are 2 disks mounted at `/mnt/hd1` and `/mnt/hd2` locations,
  your mfshdd.cfg file should look like this:

  ```
  /mnt/hd1
  /mnt/hd2
  ```

  Remember that chunk servers are run as user **mfs**, so directories above need appropriate permissions:

  ```
  $ chown -R mfs:mfs /mnt/hd1
  $ chown -R mfs:mfs /mnt/hd2
  ```

* Allow chunk server to be run as a service

   As before, it can be achieved by editing `/etc/default/lizardfs-chunkserver` file:

   `LIZARDFSCHUNKSERVER_ENABLE=true`

* Type

  `$ service lizardfs-chunkserver start`

  and congratulate yourself on launching your first LizardFS chunk server.

# Cgi server installation

 Cgi server offers Web-based GUI that presents LizardFS status and various statistics.

* Install cgi package:  

 `$ dpkg -i lizardfs-cgi_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

* Install cgi-server package:  

 `$ dpkg -i lizardfs-cgiserv_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

* Set mfsmaster host in `/etc/hosts` file. For our example configuration it would be:

  `192.168.16.100 mfsmaster`

* Allow cgi-server to be run as service by editing `/etc/default/lizardfs-cgiserv` file:

  `LIZARDFSCGISERV_ENABLE=true`

* Run your cgi-server

  `service lizardfs-cgiserv start`

* Web interface is now available.

  Assuming that lizardfs-cgiserv is installed on machine `192.168.10.11`, you can access LizardFS panel at `http://192.168.10.11:9425/mfs.cgi?masterhost=mfsmaster`

# Connecting clients to LizardFS installation

 The most exciting part of this tutorial - you will finally be able to store files on your installation!

* Install client package:

 `$ dpkg -i lizardfs-client_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`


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

 `$ dpkg -i lizardfs-adm_*.deb`  

  if installing package fails due to dependency problems, run:  

 `$ apt-get -f install`

* See variety of options by running those commands:

 `$ man lizardfs-admin` or `$ lizardfs-admin -h`
