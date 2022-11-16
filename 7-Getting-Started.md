Our recommended way to install a production ready EOS instance is using RPM configuration.

# Get an EOS Instance in 5 minutes using new EOS5 configuration

We will start setting up a complete EOS installation on a single physical machine. Later we will demonstrate the steps to add high-availablity to MGMs/QDBs and how to scale-out FST nodes.

Grab a machine with CentOS7,8,8/9 Stream. Only the repository setup differs for these platforms.

```
yum-config-manager --add-repo "https://storage-ci.web.cern.ch/storage-ci/eos/diopside/tag/testing/el-9s/x86_64/"
yum-config-manager --add-repo "https://storage-ci.web.cern.ch/storage-ci/eos/diopside-depend/el-9s/x86_64/"