# 3.9.6
* erasure codes
* rework of engine responsible for reading chunks
* per directory quotas
* ACL + secondary groups support
* performance: readahead
* debug: logs in Windows client
* improved interaction with old chunkservers and mounts
* fixes:
 * chunkserver: deny replication during scan
 * chunkserver: atomic replication
 * chunkserver: sending proper error codes to master
 * global file locks disabled by default
 * master: proper handling of replication limits
 * chunkserver: removed use of splice system call

# 3.9.8
 * master: reduce memory usage
 * master: possibility to store names on disk (reduce memory usage)
 * performance: sorting chunkservers by load
 * minimal goal setting (proof of concept)
