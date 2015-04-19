There are substantial changes to 'saga_cmd' Boolean parameters with the release of SAGA GIS version 2.1.3 (2014-10-30). Simply, Boolean parameters are now passed as an option not a "switch".

See [SAGA Release Wiki](http://sourceforge.net/p/saga-gis/wiki/Compatibility%202.1.3/) for details.

---
[2015-04-19, Rainer Hurling]  
Volker Wichmann, one of the core SAGA GIS devs, introduced a prototype of some python scripts, which work as a saga_cmd_param_interface generator [1]. After editing **environment.py**, running **param_interface.py** generates simple text-based descriptions of the saga_cmd parameter. It can be used for all SAGA GIS versions [2].

[1] http://sourceforge.net/p/saga-gis/code-0/2472/  
[2] http://sourceforge.net/p/saga-gis/wiki/SAGA%20Release%20Information/

Shouldn't we be able to use this script and informations to improve RSAGA?

---
