# 3.9.6
* erasure codes
* rework of engine responsible for reading chunks
* per directory quotas
* ACL + secondary groups support
* performance: readahead
* debug: logs in Windows client
* improved interaction with old chunkservers and mounts
* fixes:
 * chunkserver: deny replication during scan [#349][]
 * chunkserver: atomic replication
 * chunkserver: sending proper error codes to master
 * global file locks disabled by default
 * master: proper handling of replication limits [#367][]
 * chunkserver: removed use of splice system call [#378][]

[#349]: https://github.com/lizardfs/lizardfs/issues/349
[#367]: https://github.com/lizardfs/lizardfs/issues/367
[#378]: https://github.com/lizardfs/lizardfs/issues/378


# 3.9.8
 * master: reduce memory usage
 * master: possibility to store names on disk (reduce memory usage)
 * performance: sorting chunkservers by load
 * minimal goal setting (proof of concept)
