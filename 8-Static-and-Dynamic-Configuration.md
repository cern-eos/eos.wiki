EOS has two parts of configuration:
* **External** configuration files - e.g. shared library location implementing a component and **static** configuration - these files are typically once edited and during the lifetime of an instance very infrequently changed - a change of these files **always requires a service restart**!

* **Internal** configuration - e.g. configuration of filesystems, policies, mappings aso - these are stored using the EOS configuration engine inside EOS itself - any change is immediately active and **never requires a server restart**!

There are two ways to store external configuration. The EOS5 configuration aims to make the configuration more transparent and simpler. 

* Classical configuration (coming from EOS4)
* EOS5 configuration

**NOTE**
EOS5 configuration is not used at CERN in production (for historical reasons).
