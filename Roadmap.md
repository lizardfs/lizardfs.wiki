# 3.9.6
* erasure codes
* rework of engine responsible for reading chunks
* quota on directory
* ACL + secondary groups support
* Performance: readahead
* Debug: Logs in Windows client
* improved interaction with old chunkservers and mounts
* Many bug fixes
 * Chunkserver: Deny replication during scan
 * Chunkserver: Atomic replication
 * Chunkserver: Sending proper error code to master (instead of error success) 
 * Global file locks disabled by default
 * Master: Proper handling of replication limits
 * Chunkserver: Remove use of splice function.

# 3.9.8
 * Master: Reduce memory usage
 * Master: Posiibility to store names on disk (reduce memory usage)
 * Performance: Chunkservers by load
