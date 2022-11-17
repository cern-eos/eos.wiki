# Classical Configuration

The classical configuration includes the following configuration files:

| Service | Configuration File             | Type |
|---------|--------------------------------|------|
| MGM     | /etc/xrd.cf.mgm                | XRootD |
| FST     | /etc/xrd.cf.fst                | XRootD | 
| MQ      | /etc/xrd.cf.mq                 | XRootD |
| QDB     | /etc/xrootd/xrootd-quarkdb.cfg | XRootD |
| ALL     | /etc/sysconfig/eos_env         | Sysconfig |

You can find an example `sysconfig` file with explanation of configuration variables under `/etc/sysconfig/eos_env.example`
The configuration files coming from an RPM installation have useful default settings. The main changes required in the static xrootd configuration files are concerning plug-ins (e.g. add HTTP(s) plug-ins) or authentication mechanisms and their logical ordering. Individual configuration settings are picked up in topical chapters. 

# Classical `systemd` Services
The systemctl services for the four types of daemon are:
```
systemctl start|stop|status xrootd@quarkdb
systemctl start|stop|status eos@mq
systemctl start|stop|status eos@mgm
systemctl start|stop|status eos@fst
```
The logical startup order justified by their dependencies should be: 
1. QDB
2. MQ
3. MGM
4. FSTs

The MGM service requires QDB and MQ to be up.
The FST Service requires MGM, QDB and MQ to be up.
QDB and MQ service have no dependencies.

# Start `systemd` Services at Boot
To start EOS services when a machine boots one needs only to enable the corresponding `systemd` service:
```
systemctl enable xrootd@quarkdb
systemctl enable eos@mq
systemctl enable eos@mgm
systemctl enable eos@fst
```

# Classical Service Logfiles

| Service | Logfile Location               | Type |
|---------|--------------------------------|------|
| MGM     | /var/log/eos/mgm               | EOS  |
| FST     | /var/log/eos/fst               | EOS  | 
| MQ      | /var/log/eos/mq                | EOS  |
| QDB     | /var/log/xrootd/quarkdb        | QDB  |

The EOS logfiles are usually called xrdlog.(service). In the MGM directory there are sublogfiles, which filter out log lines from the main logfile:
```
Balancer.log                  : log information for the balancer service
Clients.log                   : log information for client calls to the MGM
Converter.log                 : log information of the converter service
DrainJob.log                  : log information for draining
eosxd-logtraces.log           : traces requested using 'eos fusex evict ... sendlog' from clients
eosxd-stacktraces.log         : traces requested using 'eos fusex evict ... stracktrace' from clients
error.log                     : all message with ERROR level from FSTs
FileInspector.log             : log information for the file inspector service
GeoBalancer.log               : log information for the GEO balancer service
GeoTreeEngine.log             : log information for the GEO tree engine
GroupBalancer.log             : log information for the group balancer
GroupDrainer.log              : log information for the group drainer
Grpc.log                      : log information for the GRPC server
Http.log                      : log information for the HTTP(S) server
logbook.log                   : annotated commands stored in the logbook on user request
LRU.log                       : log information for the LRU service
Master.log                    : log information for HA master transitions
MetadataFlusher.log           : log information for the metadata flusher
Mounts.log                    : log information for FUSE mount/umount
OAuth.log                     : log information for OAUTH authentication
Recycle.log                   : log information for the Recycle (purging) service
ReplicationTracker.log        : log information for the Replication tracker service
WFE::Job.log                  : log information for Workflow Engine jobs
WFE.log                       : log information for the Workflow Engine
xrdlog.mgm                    : main log file with all log messages
ZMQ.log                       : log information for the ZMQ server
```



 