EOS has two parts of configuration:
* **External** configuration files - e.g. shared library location implementing a component and **static** configuration - these files are typically once edited and during the lifetime of an instance very infrequently changed - a change of these files **always requires a service restart**!

* **Internal** configuration - e.g. configuration of filesystems, policies, mappings aso - these are stored using the EOS configuration engine inside EOS itself - any change is immediately active and **never requires a server restart**!

There are two methods to store external configuration: the classical EOS4 and the newer EOS5 approach. The EOS5 configuration aims to make the configuration more transparent and simpler using variable substitution for hostnames aso.

* EOS4/Classical configuration 
* EOS5/New configuration

**NOTE**
EOS5 configuration is not (yet) used in production instances at CERN.
