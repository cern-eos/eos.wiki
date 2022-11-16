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




 