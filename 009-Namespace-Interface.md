The namespace interface `eos ns` has the main purpose to provide status and performance information about the namespace.

It provides optional sub-commands `[stat|mutex|compact|master|cache]` : 
* `eos ns stat` - adds namespace rate, counter and execution time measurements for individual functions executed in the namespace
* `eos ns mutex` - allows to display or modify mutex contention measurements, deadlock and order violation detection
* `eos ns compact` - this command is deprecated since EOS5 and has no functionality anymore
* `eos ns master` - allows to inspect the logging of an active/passive MGM and state transitions
* `eos ns cache` - allows to change the in-memory cache settings for files and directories

# Namspace Interface Display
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

# Namespace Interface Statistics Display
To add detailed statistic counters, one can use:
```
eos ns stat                     # see aggregated counters,rates,timings for all users aggregated
eos ns stat -m                  # output the previous in key-value monitoring format
eos ns stat -a                  # see individual user/group measurements
eos ns stat -a -m               # output the previous in key-value monitoring format
eos ns stat -a [-m] -n          # don't output user/group names, just IDs
```

Here is an example output of `eos ns stat`, the header columns are explained here:
```
* who                  : all => aggreation over all users  
* sum                  : number of times this command has been called since instance startup
* 5s                   : average rate in Hz during the last 5s
* 1min                 : average rate in Hz during the last minutes
* 5min                 : average rate in Hz during the last 5 minutes
* 1h                   : average rate in Hz during the last 1 hour
* exec(ms)             : average execution time for this command for the last 100 executions
* sigma(ms)            : standard deviation for the average before
* 99p(ms)              : 99 percentile for the average before
* max(ms)              : maximum for the average before
* cumul                : accumulated execution time for all commands executed since instance start
```

```
┌───┬───────────────────────────────────────────┬────────┬────────┬────────┬────────┬────────┬────────┬─────────┬────────┬────────┬────────┐
│who│command                                    │     sum│      5s│    1min│    5min│      1h│exec(ms)│sigma(ms)│ 99p(ms)│ max(ms)│   cumul│
└───┴───────────────────────────────────────────┴────────┴────────┴────────┴────────┴────────┴────────┴─────────┴────────┴────────┴────────┘
 
 all Access                                      612.20 M   989.50  1177.05  1568.29  1745.82     -NA-      -NA-     -NA-     -NA-     -NA- 
 all AccessControl                                    283     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all AdjustReplica                                 1.40 K     0.00     0.00     0.00     0.00     1.75      6.97    54.07    44.14       4s 
 all AttrGet                                      21.25 M    20.25    33.44    56.27    47.83     0.17      0.46     4.63     0.74       2h 
 all AttrLs                                        1.22 G  1131.00  2092.27  2429.77  2607.00     0.21      1.59    15.99     0.13      16h 
 all AttrRm                                        2.50 K     0.00     0.00     0.00     0.01     0.21      0.18     1.88     0.49       0s 
 all AttrSet                                     101.75 K     0.00     0.07     0.17     0.13     0.35      1.37    13.83     2.25      20s 
 all BulkRequestBusiness::getBulkRequest                0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all BulkRequestBusiness::getStageBulkRequest           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all BulkRequestBusiness::saveBulkRequest               0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Cd                                                15     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Checksum                                           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Chmod                                       158.80 K     0.00     0.15     0.15     0.14     0.42      1.61    16.39     0.70       1m 
 all Chown                                         4.04 K     0.00     0.00     0.01     0.01     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Commit                                       37.76 M    13.50   118.27   106.89    89.53     2.33      5.87    23.52    23.25       2d 
 all CommitFailedFid                                    0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all CommitFailedNamespace                              0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all CommitFailedParameters                             0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all CommitFailedUnlinked                        347.40 K     0.00     0.00     0.72     0.23     -NA-      -NA-     -NA-     -NA-     -NA- 
 all ConversionDone                                     0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all ConversionFailed                                   0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all CopyStripe                                       612     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Delay::threads::101837                        3.74 K     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Delay::threads::102888                        1.55 K     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 ... 
 ...
 all DrainCentralFailed                            3.42 K     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all DrainCentralStarted                           1.96 M     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all DrainCentralSuccessful                        1.96 M     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Drop                                         14.62 M     4.25    18.68    28.03    28.37     0.29      0.09     0.56     0.56       1d 
 all DropStripe                                       872     0.00     0.00     0.00     0.00     0.29      0.32     2.81     1.41       0s 
 all DumpMd                                        8.37 K     0.00     0.00     0.00     0.03     -NA-      -NA-     -NA-     -NA-     -NA- 
 all EAccess                                      46.58 M    34.50    54.93    56.34    73.61     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::BEGINFLUSH                        1.93 M     2.75     2.27     1.97     3.27     0.01      0.00     0.02     0.02      22s 
 all Eosxd::ext::CREATE                           11.12 M     1.00    47.64    36.13    20.73     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::CREATELNK                       287.03 K     0.00     0.00     0.02     0.07     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::DELETE                            8.56 M     0.00     0.15     2.16     5.81     1.56      1.54    14.19     5.24       6h 
 all Eosxd::ext::DELETELNK                       283.06 K     0.00     0.00     0.02     0.06     0.26      0.15     1.60     0.51       1m 
 all Eosxd::ext::ENDFLUSH                          1.93 M     2.50     2.24     2.45     3.24     0.01      0.00     0.03     0.03      23s 
 all Eosxd::ext::GET                              17.40 M   148.75    30.88    47.78    44.13     0.04      0.04     0.24     0.22       5h 
 all Eosxd::ext::GETCAP                          249.79 M   123.00   113.54   217.52   290.05     0.27      0.89     9.16     0.31      23h 
 all Eosxd::ext::GETLK                             6.62 K     0.00     0.00     0.01     0.01     0.01      0.00     0.03     0.02       0s 
 all Eosxd::ext::LS                              267.49 M   128.50   123.24   230.66   314.07     0.43      0.47     3.03     2.71       2d 
 all Eosxd::ext::LS-Entry                          4.93 G  2515.75  2636.56  4773.92  5748.08     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::MKDIR                           860.27 K     0.00     0.49     0.69     2.16     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::MV                               62.39 K     0.00     0.00     0.26     0.06     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::RENAME                            1.62 M     0.00     0.12     0.53     0.85     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::RM                                9.66 M     0.00     0.15     2.30     6.28     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::RMDIR                           817.21 K     0.00     0.00     0.11     0.41     1.20      0.82     4.18     3.78      12m 
 all Eosxd::ext::SET                              56.21 M     6.75   119.19    97.08    73.01     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::ext::SETDIR                            3.69 M     0.00     0.78     2.22     4.07     0.27      0.56     5.73     0.60      24m 
 all Eosxd::ext::SETFILE                          52.17 M     6.75   118.41    94.85    68.87     0.32      0.41     4.18     0.77      15h 
 all Eosxd::ext::SETLK                             1.78 M     0.00     0.07     2.83     1.50     0.01      0.01     0.05     0.04      28s 
 all Eosxd::ext::SETLKW                            1.10 M     1.00     1.00     1.15     1.17    11.67      0.26    13.96    12.73       3h 
 all Eosxd::ext::SETLNK                          347.46 K     0.00     0.00     0.02     0.08     0.35      0.68     6.98     1.24       2m 
 all Eosxd::ext::UPDATE                           42.08 M     5.75    70.93    59.42    48.72     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::int::AuthRevocation                    2.80 M     0.00     0.15     1.68     2.10     0.02      0.03     0.30     0.16      21s 
 all Eosxd::int::BcConfig                        204.40 K     0.25     0.24     0.28     0.35     0.01      0.00     0.03     0.02       2s 
 all Eosxd::int::BcDeletion                        9.56 M     0.00     0.15     2.30     6.28     0.01      0.01     0.05     0.04      28m 
 all Eosxd::int::BcDeletionExt                     3.50 M    20.00     5.76     6.20     4.57     0.01      0.00     0.03     0.02       1m 
 all Eosxd::int::BcDropAll                       198.89 K     0.25     0.24     0.28     0.35     0.02      0.00     0.03     0.03       3s 
 all Eosxd::int::BcMD                             53.24 M     6.50   118.69    88.87    70.83     0.01      0.00     0.02     0.02       3h 
 all Eosxd::int::BcMDSup                         263.14 M     0.00     0.00    25.84    99.11     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::int::BcRefresh                        12.39 M     0.00     0.44     3.83     8.18     0.02      0.02     0.10     0.10      11m 
 all Eosxd::int::BcRefreshExt                     27.37 M    80.75    74.95    84.87    68.11     0.01      0.01     0.07     0.06       2h 
 all Eosxd::int::BcRefreshExtSup                 108.03 M     0.00     0.00     8.20    28.24     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::int::BcRefreshSup                     47.42 M     0.00     0.00     0.00    20.91     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::int::BcRelease                        12.40 M     0.00     0.44     3.90     8.20     0.01      0.01     0.10     0.05      52m 
 all Eosxd::int::BcReleaseExt                     21.32 M    47.25    24.25    71.48    62.38     0.00      0.01     0.05     0.05       5m 
 all Eosxd::int::DeleteEntry                      17.59 M     0.00     0.03     1.19     1.24     0.02      0.00     0.04     0.03       5m 
 all Eosxd::int::FillContainerCAP                611.91 M   411.75   275.78   586.62   715.28     0.17      0.89     9.05     0.13      14h 
 all Eosxd::int::FillContainerMD                   1.12 G  2233.25  1285.92  1171.27  1456.71     0.06      0.20     2.03     0.10       1d 
 all Eosxd::int::FillFileMD                        4.38 G   989.25  1651.12  4043.64  4775.40     0.01      0.00     0.02     0.02      16h 
 all Eosxd::int::Heartbeat                       211.83 M   273.25   394.36   409.23   552.32     0.03      0.11     1.13     0.12       4h 
 all Eosxd::int::MonitorCaps                     759.91 K     1.00     0.95     1.11     1.15    28.66     79.18   281.70   276.66       4h 
 all Eosxd::int::MonitorHeartBeat                773.53 K     0.75     0.98     1.15     1.18     8.30     11.54    46.61    41.56      52m 
 all Eosxd::int::RefreshEntry                     29.23 M    30.00    84.98    66.38    52.00     0.03      0.01     0.06     0.06      20m 
 all Eosxd::int::ReleaseCap                       27.40 M     1.25     0.17     2.98     5.32     0.02      0.01     0.07     0.05       9m 
 all Eosxd::int::SendCAP                           5.69 M     0.00     0.00     0.04     5.44     0.02      0.01     0.07     0.05       1m 
 all Eosxd::int::SendMD                            8.40 M     0.00     2.08     5.14     7.60     0.01      0.01     0.04     0.03       1m 
 all Eosxd::int::Store                           602.26 M   407.50   269.90   504.02   705.10     0.02      0.00     0.03     0.03       4h 
 all Eosxd::int::ValidatePERM                      9.38 M     3.50    15.42    10.64     7.14     0.12      0.29     2.37     1.71       3h 
 all Eosxd::prot::LS                             590.33 M   673.25   350.66   565.11   748.29     0.20      0.37     2.87     1.61       5d 
 all Eosxd::prot::SET                             72.61 M    13.00   124.92   107.26    88.47     0.85      2.49    11.69    11.69       1d 
 all Eosxd::prot::STAT                            72.93 M   423.25   113.90   117.07   144.15     0.23      0.17     1.77     0.47       1d 
 all Eosxd::prot::evicted                         25.36 K     0.50     0.17     0.08     0.07     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::prot::mount                          198.89 K     0.25     0.24     0.28     0.35     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::prot::offline                         16.10 K     0.00     0.07     0.08     0.07     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Eosxd::prot::umount                         186.20 K     0.25     0.31     0.26     0.24     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Exists                                       32.53 M   100.50    25.19    22.91    29.91     0.18      0.09     0.54     0.52       2h 
 all FileInfo                                     24.22 M    70.75    38.42    41.18    41.16     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Find                                        621.96 K     0.25     0.19     0.51     0.45     1.18      2.89    16.82    14.61       1h 
 all FindEntries                                   4.60 M     0.50     7.37     6.91     2.97     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse                                               0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Access                                        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Checksum                               483.31 K     0.00     0.14     0.03     1.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Chmod                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Chown                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Mkdir                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Stat                                    44.02 K     0.00     0.07     0.16     0.13     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Statvfs                                  2.56 M     5.00     4.03     5.03     5.46     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-Utimes                                        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Fuse-XAttr                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all GetFusex                                           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all GetMd                                        81.03 M   306.75   168.15   230.45   167.20     -NA-      -NA-     -NA-     -NA-     -NA- 
 all GetMdLocation                                      6     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all HashGet                                      20.51 G 16011.00 56173.54 36789.02 33583.27     -NA-      -NA-     -NA-     -NA-     -NA- 
 all HashSet                                       2.90 G  3942.50  4238.42  5160.53  5425.47     -NA-      -NA-     -NA-     -NA-     -NA- 
 all HashSetNoLock                                      0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-COPY                                    64.27 K     0.50     0.39     2.65     3.03     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-DELETE                                 133.00 K    20.00     4.68     2.55     1.41     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-GET                                      2.98 M    24.25    31.00     7.44     3.92     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-HEAD                                    98.87 K     2.25     2.86     4.83     6.20     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-LOCK                                         16     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-MKCOL                                   93.92 K     0.00     0.00     0.10     0.09     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-MOVE                                    25.64 K     0.00     0.00     0.02     0.03     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-OPTIONS                                       5     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-POST                                   540.08 K     6.50     6.10    18.93    24.46     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-PROPFIND                                57.52 M    90.75   111.24   157.86   149.35     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-PROPPATCH                                     0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-PUT                                      2.58 M     1.25     2.02    10.12     9.52     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-TRACE                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Http-UNLOCK                                       16     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all IdMap                                         1.19 G  1297.25  1363.63  1452.83  1690.05     0.04      0.01     0.07     0.07       1d 
 all LRUFind                                            0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Ls                                            2.82 K     0.00     0.02     0.00     0.01     -NA-      -NA-     -NA-     -NA-     -NA- 
 all MarkClean                                          0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all MarkDirty                                          0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Mkdir                                         6.94 M    20.00     5.08     4.94     6.91     0.65      0.68     5.39     3.82       8m 
 all Motd                                               7     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all MoveStripe                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Newfind                                            1     0.00     0.00     0.00     0.00  4744.00      0.00  4744.00  4744.00       4s 
 all NewfindEntries                                6.40 K     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all NsLockR                                       9.51 G  8018.00  9588.22 12451.45 13669.57     -NA-      -NA-     -NA-     -NA-     -NA- 
 all NsLockW                                     163.83 M   109.25   324.59   337.82   271.71     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Open                                        119.59 M    91.25   124.71   115.07   132.60     0.65      0.71     7.40     2.36       3d 
 all OpenDir                                     482.14 M    39.00   783.88   734.32   715.38     1.30      3.08    16.92    13.28       1d 
 all OpenDir-Entry                                12.37 G  1068.25  8288.78 10319.15 26755.20     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedCreate                                   1     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedENOENT                                 352     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedExists                                 156     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedNoUpdate                                 0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedPermission                          3.30 K     0.00     0.00     0.02     0.01     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedQuota                             360.72 K     0.00     0.00     0.04     0.24     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedReconstruct                              0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFailedRedirectLocal                            0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenFileOffline                                  704     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenLayout                                   10.96 K     0.00     0.00     0.01     0.01     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenProc                                    531.80 M   317.75   260.27   476.06   634.66     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenRead                                    104.00 M    83.75    72.64    67.27   100.06     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenRedirectLocal                                  0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenShared                                         0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenStalled                                        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenWrite                                    12.60 M     1.25    49.88    37.67    22.67     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenWriteCreate                               1.65 M     1.25     1.49     7.70     6.12     -NA-      -NA-     -NA-     -NA-     -NA- 
 all OpenWriteTruncate                             1.32 M     0.00     0.68     2.71     3.75     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Prepare                                          190     0.00     0.00     0.00     0.00     0.49      0.59     5.71     2.08       1s 
 all QuarkSyncTimeAccounting                       7.14 M     8.25     5.03     8.28    10.40     4.12      2.43    16.77    13.52       9m 
 all QueryResync                                        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Quota                                        93.64 K     0.50     0.07     0.08     0.15     -NA-      -NA-     -NA-     -NA-     -NA- 
 all QuotaLockR                                    1.06 G   588.00  1363.17  1974.57  1846.20     -NA-      -NA-     -NA-     -NA-     -NA- 
 all QuotaLockW                                   25.96 K     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all ReadLink                                           0     0.00     0.00     0.00     0.00     0.36      2.68    27.05     0.62      40m 
 all Recycle                                            0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Redirect                                           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all RedirectENOENT                                     0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all RedirectENONET                                     0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all RedirectR                                          0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all RedirectR-Master                                   0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all RedirectW                                          0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Rename                                        6.50 M    20.00     4.92     4.32     6.46     1.11      0.36     2.82     2.11       1h 
 all ReplicaFailedChecksum                            863     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all ReplicaFailedSize                                180     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Rm                                            9.03 M    20.00     5.27     5.84     7.69     2.39      0.73     5.47     4.70       5h 
 all RmDir                                       550.83 K     0.00     0.03     0.09     0.17     0.23      0.21     1.42     1.29       2m 
 all Schedule2Balance                              6.66 M    10.25    12.88    16.55    24.56     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Schedule2Delete                               2.35 M     2.75     4.02     4.63     4.51     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Scheduled2Balance                             6.66 M    10.50    12.90    22.60    24.88     4.79      7.75    50.93    50.46       1d 
 all Scheduled2Delete                             14.61 M     8.75    19.58    34.61    33.38     0.49      2.97    21.35    21.25       3h 
 all Scheduled2Drain                                    0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all SchedulingFailedBalance                            0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all SchedulingFailedDrain                              0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Stall                                            610     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Stall::threads::104503                           347     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Stall::threads::104562                             5     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 ...
 ...
 all Stat                                          2.39 G  1291.50  4115.97  4238.70  4389.46     0.06      0.03     0.31     0.13      15h 
 all Symlink                                       3.03 M    26.50    33.86    12.27    10.12     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::cancelStageBulkRequest        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::createStageBulkRequest        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::deleteStageBulkRequest        0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::getFileInfo                   0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::getStageBulkRequest           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TapeRestApiBusiness::releasePaths                  0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Touch                                         2.65 K     0.00     0.02     0.00     0.00     2.14      0.98     9.60     6.01       2m 
 all Truncate                                           0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all TxState                                            0     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all VerifyStripe                                     403     0.00     0.00     0.00     0.00     0.81      1.27     8.56     8.49       0s 
 all Version                                      13.24 K     0.00     0.05     0.03     0.02     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Versioning                                  600.85 K     0.00     0.68     1.92     1.70     0.88      1.11     9.05     6.34      11m 
 all ViewLockR                                   604.60 M   812.00   956.05  1060.62  1049.79     -NA-      -NA-     -NA-     -NA-     -NA- 
 all ViewLockW                                        916     0.00     0.00     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
 all Who                                          29.19 K     0.00     0.20     0.44     0.47     -NA-      -NA-     -NA-     -NA-     -NA- 
 all WhoAmI                                        2.64 K     0.00     0.02     0.00     0.00     -NA-      -NA-     -NA-     -NA-     -NA- 
```

When using the `-a` switch, two more sections are added with user and group specific counters for total number of commands per users and rate measurements for 5s,1min,5min and 1 hours:
```
┌───────────────┬───────────────────────────────────────────┬────────┬────────┬────────┬────────┬────────┐
│user           │command                                    │     sum│      5s│    1min│    5min│      1h│
└───────────────┴───────────────────────────────────────────┴────────┴────────┴────────┴────────┴────────┘
...
```

and
```
┌─────────────────┬───────────────────────────────────────────┬────────┬────────┬────────┬────────┬────────┐
│group            │command                                    │     sum│      5s│    1min│    5min│      1h│
└─────────────────┴───────────────────────────────────────────┴────────┴────────┴────────┴────────┴────────┘
...
```
It is recommend in case of many users to use the `eos ns stat -a -n` switch to avoid translating user and group names, which can be slow/problematic for non-existing `uid/gids`.

## Counter Legend
```
Access                                     - internal access function checking permissions
AccessControl                              - usage of 'eos access' commands
AdjustReplica                              - usage of 'eos file adjustreplica' commands
AttrGet                                    - internal get xattr calls
AttrLs                                     - internal list xattr calls
AttrRm                                     - internal delete xattr calls 
AttrSet                                    - internal set xattr calls
BulkRequestBusiness::getBulkRequest        - CTA get bulk request calls
BulkRequestBusiness::getStageBulkRequest   - CTA get stage bulk request calls
BulkRequestBusiness::saveBulkRequest       - CTA save bulk request calls
Cd                                         - internal cd calls
Checksum                                   - checksum calls
Chmod                                      - chmod calls 
Chown                                      - chown calls
Commit                                     - commit calls (triggered by each replica closed on an FST)
CommitFailedFid                            - internal meta-data mismatch during commit concerning file id
CommitFailedNamespace                      - internal failure when commiting an update to the namespace
CommitFailedParameters                     - commit call misses parameters
CommitFailedUnlinked                       - commit on a file which had already been deleted
ConversionDone                             - successful conversions
ConversionFailed                           - failed conversoins
CopyStripe                                 - calls to copy a stripe from one filesystem to another 
Delay::threads::101090                     - number of times a thread for user 101090 has been delayed to enforce a rate limit
Delay::threads::101981                     - as above for user 101981 aso ...
DrainCentralFailed                         - number of failed drain jobs
DrainCentralStarted                        - number of started drain jobs
DrainCentralSuccessful                     - number of successful drain jobs
Drop                                       - calls to drop a replica
DropStripe                                 - calls of function to drop a stripe via 'eos file drop'
DumpMd                                     - calls to dump meta-data (unused when meta-data in fst XATTR)
EAccess                                    - access is forbidden due to some 'eos access' settings
Eosxd::ext::BEGINFLUSH                     - calls indicating a FUSE client starts to flush its journal
Eosxd::ext::CREATE                         - calls to create a file via FUSE
Eosxd::ext::CREATELNK                      - calls to create a symlink via FUSE
Eosxd::ext::DELETE                         - calls to delete a file via FUSE
Eosxd::ext::DELETELNK                      - calls to delete a link via FUSE
Eosxd::ext::ENDFLUSH                       - calls indicating a FUSE client finished flushing its journal
Eosxd::ext::GET                            - calls to retrieve meta-data from a FUSE client
Eosxd::ext::GETCAP                         - calls to retrieve a capability from a FUSE client
Eosxd::ext::GETLK                          - calls to retrieve a lock from a FUSE client
Eosxd::ext::LS                             - calls to retrieve a directory listing from a FUSE client
Eosxd::ext::LS-Entry                       - number of entries retrieved by listing calls from FUSE clients
Eosxd::ext::MKDIR                          - calls to create a directory from FUSE clients
Eosxd::ext::MV                             - calls to move files between directories from FUSE clients
Eosxd::ext::RENAME                         - calls to change a file name within a directory from FUSE clients
Eosxd::ext::RM                             - calls to delete a file from FUSE clients
Eosxd::ext::RMDIR                          - calls to delete a directory from FUSE clients
Eosxd::ext::SET                            - calls to create meta-data from FUSE clients
Eosxd::ext::SETDIR                         - calls to create directory meta-data from FUSE clients
Eosxd::ext::SETFILE                        - calls to create file meta-data from FUSE clients
Eosxd::ext::SETLK                          - calls to create a shared lock from FUSE clients
Eosxd::ext::SETLKW                         - calls to create an exclusive lock from FUSE clients 
Eosxd::ext::SETLNK                         - calls to create a symbolic link
Eosxd::ext::UPDATE                         - calls to update meta-data
Eosxd::int::AuthRevocation                 - number of capabilities revoked by FUSE clients
Eosxd::int::BcConfig                       - broadcast calls with FUSE configuration
Eosxd::int::BcDeletion                     - broadcast calls with FUSE deletions triggered by FUSE clients
Eosxd::int::BcDeletionExt                  - broadcast calls with FUSE deletion triggered by non-FUSE clients
Eosxd::int::BcDropAll                      - broadcast calls to drop all capabilities on a FUSE client
Eosxd::int::BcMD                           - broadcast calls to send meta-data to a FUSE client
Eosxd::int::BcMDSup                        - broadcast calls suppressed by suppression rules 'eos fusex conf'
Eosxd::int::BcRefresh                      - broadcast calls to tell a FUSE client to refresh meta-data
Eosxd::int::BcRefreshExt                   - broadcast calls to tell a FUSE client to refresh meta-data triggered by non-FUSE clients
Eosxd::int::BcRefreshExtSup                - broadcast calls to tell a FUSE client to refresh meta-data triggered by non-FUSE clients suppressed by suppresion rules 'eos fusex conf'
Eosxd::int::BcRefreshSup                   - broadcast calls to tell a FUSE client to refresh meta-data suppressed by suppression rules 'eos fusex conf'
Eosxd::int::BcRelease                      - calls to release a capability to a FUSE client
Eosxd::int::BcReleaseExt                   - calls to release a capability to a FUSE client triggered by non-FUSE clients
Eosxd::int::DeleteEntry                    - calls to delete an entry to a FUSE client
Eosxd::int::FillContainerCAP               - calls to fill a capability for a given container for a FUSE client
Eosxd::int::FillContainerMD                - calls to fill container meta-data for a FUSE client
Eosxd::int::FillFileMD                     - calls to fill file meta-data for a FUSE client
Eosxd::int::Heartbeat                      - heartbeats from FUSE clients received
Eosxd::int::MonitorCaps                    - internal calls monitoring (expiring) capabilities of FUSE clients
Eosxd::int::MonitorHeartBeat               - internal calls monitoring (expiring) FUSE client heartbeats responsible for eviction of clients missing heartbeats
Eosxd::int::RefreshEntry                   - internal refresh entry calls
Eosxd::int::ReleaseCap                     - internal release capability calls
Eosxd::int::SendCAP                        - calls to send a capability to FUSE clients
Eosxd::int::SendMD                         - calls to send meta-data to FUSE clients
Eosxd::int::Store                          - calls to store a capability
Eosxd::int::ValidatePERM                   - calls to validate permissions when an attached capability didn't grant the required permissions
Eosxd::prot::LS                            - protocol calls to for listing
Eosxd::prot::SET                           - protocol calls to set meta-data          
Eosxd::prot::STAT                          - protocol calls to stat meta-data
Eosxd::prot::evicted                       - counter marking a client evicted (2 minutes no heart-beat)
Eosxd::prot::mount                         - number clients mount the filesystem
Eosxd::prot::offline                       - counter marking a client as offline (30 seconds no heart-beat)
Eosxd::prot::umount                        - number clients unmount the filesystem
Exists
FileInfo
Find
FindEntries
Fuse
Fuse-Access
Fuse-Checksum
Fuse-Chmod
Fuse-Chown
Fuse-Mkdir
Fuse-Stat
Fuse-Statvfs
Fuse-Utimes
Fuse-XAttr
GetFusex
GetMd
GetMdLocation
HashGet
HashSet
HashSetNoLock
Http-COPY
Http-DELETE
Http-GET
Http-HEAD
Http-LOCK
Http-MKCOL
Http-MOVE
Http-OPTIONS
Http-POST
Http-PROPFIND
Http-PROPPATCH
Http-PUT
Http-TRACE
Http-UNLOCK
IdMap
LRUFind
Ls
MarkClean
MarkDirty
Mkdir
Motd
MoveStripe
NsLockR
NsLockW
Open
OpenDir
OpenDir-Entry
OpenFailedCreate
OpenFailedENOENT
OpenFailedExists
OpenFailedNoUpdate
OpenFailedPermission
OpenFailedQuota
OpenFailedReconstruct
OpenFailedRedirectLocal
OpenFileOffline
OpenLayout
OpenProc
OpenRead
OpenRedirectLocal
OpenShared
OpenStalled
OpenWrite
OpenWriteCreate
OpenWriteTruncate
Prepare
QuarkSyncTimeAccounting
QueryResync
Quota
QuotaLockR
QuotaLockW
ReadLink
Recycle
Redirect
RedirectENOENT
RedirectENONET
RedirectR
RedirectR-Master
RedirectW
Rename
ReplicaFailedChecksum
ReplicaFailedSize
Rm
RmDir
Schedule2Balance
Schedule2Delete
Scheduled2Balance
Scheduled2Delete
Scheduled2Drain
SchedulingFailedBalance
SchedulingFailedDrain
Stall
Stall::threads::112541
Stall::threads::127773
Stall::threads::134033
Stall::threads::152755
Stall::threads::155709
Stall::threads::22043
Stall::threads::52999
Stall::threads::81826
Stat
Symlink
TapeRestApiBusiness::cancelStageBulkRequest
TapeRestApiBusiness::createStageBulkRequest
TapeRestApiBusiness::deleteStageBulkRequest
TapeRestApiBusiness::getFileInfo
TapeRestApiBusiness::getStageBulkRequest
TapeRestApiBusiness::releasePaths
Touch
Truncate
TxState
VerifyStripe
Version
Versioning
ViewLockR
ViewLockW
Who
WhoAmI
NsLockRWait:spl
NsLockRWait:min
NsLockRWait:avg
NsLockRWait:max
NsLockWWait:spl
NsLockWWait:min
NsLockWWait:avg
NsLockWWait:max
QuotaLockRWait:spl
QuotaLockRWait:min
QuotaLockRWait:avg
QuotaLockRWait:max
QuotaLockWWait:spl
QuotaLockWWait:min
QuotaLockWWait:avg
QuotaLockWWait:max
ViewLockRWait:spl
ViewLockRWait:min
ViewLockRWait:avg
ViewLockRWait:max
ViewLockWWait:spl
ViewLockWWait:min
ViewLockWWait:avg
ViewLockWWait:max
```



