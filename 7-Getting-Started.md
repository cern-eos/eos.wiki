Our recommended way to install a production ready EOS instance is using RPM configuration.

# Get an EOS Instance in 5 minutes using new EOS5 configuration

We will start setting up a complete EOS installation on a single physical machine. Later we will demonstrate the steps to add high-availablity to MGMs/QDBs and how to scale-out FST nodes. All commands have to be issued using the `root` account!

Grab a machine with CentOS7,8,8/9 Stream. Only the repository setup differs for these platforms (shown is the CentOS9 Stream installation):

### Installation
```
yum-config-manager --add-repo "https://storage-ci.web.cern.ch/storage-ci/eos/diopside/tag/testing/el-9s/x86_64/"
yum-config-manager --add-repo "https://storage-ci.web.cern.ch/storage-ci/eos/diopside-depend/el-9s/x86_64/"
yum install eos-server
```

### Start Services 
We will startup four services in a manual way to get a better understanding about the procedure and the used configuration.

**NOTE**
After each `daemon run` the shell should hang with the daemon in foreground. If the startup fails, the process will exit. If the startup is successfull use `Control-Z `and type `bg` to put the process in the background and continue with the next service until all four have been started.
```
eos daemon run mq 
eos daemon run qdb
eos daemon run mgm
eos daemon run fst
```

**NOTE**
Each command prints commands executed during the daemon initialization phase and the XRootD configuration file used. In reality each EOS service is an XRootD server process with dedicated plug-in and configuration.

### Using the CLI
Your EOS installation is now up and running. We are now starting the CLI to inspect and configure our EOS instance:

```
[root@vm root]# eos version
EOS_INSTANCE=eosdev
EOS_SERVER_VERSION=5.1.2 EOS_SERVER_RELEASE=5.1.2
EOS_CLIENT_VERSION=5.1.2 EOS_CLIENT_RELEASE=5.1.2

[root@vm root]# eos whoami
Virtual Identity: uid=0 (0,3,99) gid=0 (0,4,99) [authz:sss] sudo* host=localhost domain=localdomain
```
You can navigate the namespace using well known commands:

```
[root@vm root]# eos ls -la /eos/
drwxrwx--x   1 root     root            23249 Jan  1  1970 .
drwxr-x--x   1 root     root                0 Jan  1  1970 ..
drwxrwx--x   1 root     root            23249 Aug 18 17:28 dev
```

The default EOS instance name is *eosdev* and in every EOS instance you will the find the pre-created directory structure like shown:
```
[root@vm root]# eos find -d /eos/ 
path=/eos/
path=/eos/dev/
path=/eos/dev/proc/
path=/eos/dev/proc/archive/
path=/eos/dev/proc/clone/
path=/eos/dev/proc/conversion/
path=/eos/dev/proc/recycle/
path=/eos/dev/proc/tape-rest-api/
path=/eos/dev/proc/tape-rest-api/bulkrequests/
path=/eos/dev/proc/tape-rest-api/bulkrequests/evict/
path=/eos/dev/proc/tape-rest-api/bulkrequests/stage/
path=/eos/dev/proc/token/
path=/eos/dev/proc/tracker/
path=/eos/dev/proc/workflow/
```
 
