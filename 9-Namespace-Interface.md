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
ALL      Replication                      is_master=true master_id=engine.dyndns.cern.ch:1094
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

ALL      Replication                      is_master=true master_id=engine.dyndns.cern.ch:1094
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
```

We will now discuss every section and their meaning:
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



 
