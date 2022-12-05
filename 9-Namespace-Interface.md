The namespace interface `eos ns` has the main purpose to provide status and performance information about the namespace. 

Here you see a typical output of an `eos ns` command:
```
# ------------------------------------------------------------------------------------
# Namespace Statistics
# ------------------------------------------------------------------------------------
# Namespace Statistics
# ------------------------------------------------------------------------------------
ALL      Files                            100000 [booted] (0s)
ALL      Directories                      66637
ALL      Total boot time                  0 s
ALL      Contention                       write: 0.00 % read:0.00 %
# ------------------------------------------------------------------------------------
ALL      Replication                      is_master=true master_id=mgm.cern.ch:1094
# ------------------------------------------------------------------------------------
ALL      files created since boot         6
ALL      container created since boot     0
# ------------------------------------------------------------------------------------
ALL      current file id                  22
ALL      current container id             322347
# ------------------------------------------------------------------------------------
ALL      eosxd caps                       0 c: 0 cc: 0 cic: 0 ic: 0
ALL      eosxd clients                    1
ALL      eosxd active clients             0
ALL      eosxd locked clients             0
# ------------------------------------------------------------------------------------
ALL      File cache max num               40000000
ALL      File cache occupancy             13
ALL      In-flight FileMD                 0
ALL      Container cache max num          5000000
ALL      Container cache occupancy        16
ALL      In-flight ContainerMD            0
# ------------------------------------------------------------------------------------
ALL      eosViewRWMutex peak-latency      0ms (last) 0ms (1 min) 0ms (2 min) 0ms (5 min)
# ------------------------------------------------------------------------------------
ALL      QClient overall RTT              0ms (min)  0ms (avg)  18ms (max)  
ALL      QClient recent peak RTT          1ms (1 min) 1ms (2 min) 1ms (5 min)
# ------------------------------------------------------------------------------------
ALL      memory virtual                   3.75 GB
ALL      memory resident                  195.15 MB
ALL      memory share                     48.03 MB
ALL      memory growths                   1.48 GB
ALL      threads                          379
ALL      fds                              428
ALL      uptime                           59205
# ------------------------------------------------------------------------------------
ALL      drain info                       pool=drain          min=10  max=100  size=10   queue_sz=0
ALL      fsck info                        pool=fsck           min=2   max=20   size=2    queue_sz=0
ALL      converter info                   pool=converter      min=8   max=100  size=8    queue_sz=0
ALL      balancer info                    space=default
# ------------------------------------------------------------------------------------
ALL      tracker info                     tracker=balance size=413
ALL      tracker info                     tracker=convert size=0
ALL      tracker info                     tracker=drain size=22
# ------------------------------------------------------------------------------------
```

We will now discuss every section and their meaning.

## Main Section
```
# ------------------------------------------------------------------------------------
ALL      Files                            100000 [booted] (0s)
ALL      Directories                      66637
ALL      Total boot time                  0 s
ALL      Contention                       write: 0.00 % read:0.00 %
# ------------------------------------------------------------------------------------
```
### Files

The `Files` line shows there are 100k files in this namespace and the namespace is up (booted). The time in brackets is the time it took to bring the file namespace up. The part of the boot procedure bringing up the view on all files contains only a very short safety check to see if the stored next free file identifier is correct e.g. there are no higher file ids stored in the namespace already. It is important that the the next free file identifier is correct because otherwise there is a risk to overwrite existing files when new files are created. 

### Directories
The `Directories` line shows the number of directories currently stored in the namespace. 

### Total boot time 
Total boot time is the total time to get the namespace into operational state (0s).

### Contention
Contention expresses the ratio between wait time to obtain the namespace lock for `read` or `write` and the usage time of the namespace lock for `read` or `write` in percent. 100% means, that the average wait time to obtain a mutex is identical to the average time it is used afterwards.  

## Replication Section
```
# ------------------------------------------------------------------------------------
ALL      Replication                      is_master=true master_id=mgm.cern.ch:1094
# ------------------------------------------------------------------------------------
```
This fields describe if this MGM is currently the master `is_master=true` and output the URL of the currently active MGM node `master_id=mgm.cern.ch:1094`

## Creation Section
```
# ------------------------------------------------------------------------------------
ALL      files created since boot         6
ALL      container created since boot     0
# ------------------------------------------------------------------------------------
ALL      current file id                  22
ALL      current container id             322347
# ------------------------------------------------------------------------------------
```
These fields are self-explaining: number of files and container (directories) created since the MGM started up. The current IDs are the internal IDs for the next created file/directory. With every creation these number is incremented. IDs are never re-used!


## FUSE section
```
# ------------------------------------------------------------------------------------
ALL      eosxd caps                       0 c: 0 cc: 0 cic: 0 ic: 0
ALL      eosxd clients                    1
ALL      eosxd active clients             0
ALL      eosxd locked clients             0
# ------------------------------------------------------------------------------------
```
These section describes the situation of FUSE client access. 
### eosxd caps
The first line `eosxd caps` is low-level information, which you can ignore in most cases. A `cap` is a per-inode subscription to receive callbacks for remote changes. E.g. if client A appends to file X and client B is using the same file, it needs to receive an update about the changes on file X. The first number (0) is the total number of indodes have currently a subscription. The `c` field is the size of the lookup table to find all caps for a given client (this should be equivalent to the number of clients having any `cap`). The `cic` field is the size of the lookup table to find all inodes with a `cap` for a given client (this should be equivalent to the number of clients having any `cap`). The `ic` field is the size of the lookup table from `inode` to `cap` (this should be equivalent to the number of inodes having a `cap`). 

### eosxd clients
This is the total number of FUSE clients, which are currently connected to this MGM.

### eosxd active clients
This is the total number of FUSE clients, which were active during the last 5 minutes.

### eosxd locked clients
This is the total number of FUSE clients, which have any operation which is pending more than 5 minutes. Normally this can indicate either that an access for a given user is stalled, IO is blocked for a given file or a client is dead-locked due to a bug.

## Cache Section
```
# ------------------------------------------------------------------------------------
ALL      File cache max num               40000000
ALL      File cache occupancy             13
ALL      In-flight FileMD                 0
ALL      Container cache max num          5000000
ALL      Container cache occupancy        16
ALL      In-flight ContainerMD            0
# ------------------------------------------------------------------------------------
```

The cache section shows the current setting for the maximum number of files and container (directories) in the cache `File cache max num` (number of files) + `Container cache max num` (number of directories) and the current filling of the cache `File cache occupancy` (number of files in the cache) and `Container cache occupancy` (number of directories in the cache).

### Changing the Cache Size
The maximum number of files/container can be modified using:
```
eos ns cache set -f 100000000 # set the file cache size
eos ns cache set -d 10000000  # set the container cache size
```

### Dropping Caches
The caches can be dropped using:
```
eos ns cache drop -f # drop the file cache
eos ns cache drop -d # drop the container cache 
```
After a drop operation the occupancy value should go down to 0 and rise from there.

### Dropping single files/directories from the cache
To drop a single file or container one can execute:
```
eos ns cache drop-single-file <fileid>
```
```
eos ns cache drop-single-container <containerid>
```

## Latency Sections

```
# ------------------------------------------------------------------------------------
ALL      eosViewRWMutex peak-latency      0ms (last) 0ms (1 min) 0ms (2 min) 0ms (5 min)
# ------------------------------------------------------------------------------------
ALL      QClient overall RTT              0ms (min)  0ms (avg)  18ms (max)  
ALL      QClient recent peak RTT          1ms (1 min) 1ms (2 min) 1ms (5 min)
# ------------------------------------------------------------------------------------
```
### Namespace Peak Latency
The `eosViewRWMutex peak-latency` values measure the maximum lead time to obtain a write lock on the namespace. The values show the current measurement and the maximum in the last 1,2 or 5 minutes. The value should be most of the time `0ms` but can fluctuate for few hundred milliseconds.

### QClient overall RTT
This sections shows the measurement of the round-trip time for QuarkDB operations with the minimum, average and maximum values.
For normal operation the average time should be `0ms`, but the maximum value can exceed a second in certain circumstances.

### Qclient recent peak RTT
This sections shows the maximum value (peak) for a 1,2 and 5 minutes window in the past. 

## Resource Section
This section shows the current usage of memory by the MGM process, the growth of the memory since startup, the number of threads currently used by the MGM, the number of open filedescriptors and the uptime of the MGM process in seconds. 

```
# ------------------------------------------------------------------------------------
ALL      memory virtual                   3.75 GB
ALL      memory resident                  195.15 MB
ALL      memory share                     48.03 MB
ALL      memory growths                   1.48 GB
ALL      threads                          379
ALL      fds                              428
ALL      uptime                           59205
# ------------------------------------------------------------------------------------
```

In general the number of threads should be few hundred. If the number of threads reaches the maximum setting for the thread-pool (default is 4k threads), this points to a contention or lock problem in the MGM. 

## Service Section

The service section shows the thread-pool settings for the `drain`, `fsck` and `converter` engines and the number of entries in their queues `queue_sz`. 
```
# ------------------------------------------------------------------------------------
ALL      drain info                       pool=drain          min=10  max=100  size=10   queue_sz=0
ALL      fsck info                        pool=fsck           min=2   max=20   size=2    queue_sz=0
ALL      converter info                   pool=converter      min=8   max=100  size=8    queue_sz=0
ALL      balancer info                    space=default
# ------------------------------------------------------------------------------------
```

## Tracker Section

Whenever a file is processed by the balancer, conversion or draining engine, it is added to the file tracker for the given engine. This mechanism serves to avoid processing the same file concurrently within these engines. 

```
# ------------------------------------------------------------------------------------
ALL      tracker info                     tracker=balance size=413
ALL      tracker info                     tracker=convert size=0
ALL      tracker info                     tracker=drain size=22
# ------------------------------------------------------------------------------------
```