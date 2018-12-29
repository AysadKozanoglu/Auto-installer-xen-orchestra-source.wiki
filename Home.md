## XEN Orchestra Community edition install from source with auto-Installer Script

##### before running Auto-installer Script:

+ XENSERVER: 6.5 > and above would work fine
+ Server pool created over XenCenter Tool
+ Create a VM with XenCenter 
    + 2GB RAM, 10GB vdisk, 1 vCore CPU
    + Install Debian jessie 8.11 Core/ Base / minimal installation


#### Oneline Auto installer script for XEN Orchestra Community edition from source
execute from shell with root:
```
wget -O -  https://git.io/fhIr6 | bash
```
