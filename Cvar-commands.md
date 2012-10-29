* ```pm_list```
  List one info row for all plugins
* ```pm_listsi```
  List all registered static interfaces
* ```pm_dump <name>```
  Dump info on a specific plugins
* ```pm_dumpall```
  Dump info on all plugins
* ```pm_unload <name>```
  Unload a specific plugin using its name. Works only limited for plugins containing resources that are in use (the CryEngine usage of those objects needs to be fully cleaned up beforehand).
* ```pm_unloadall```
  Unload all plugins with the exception of the plugin manager. Works only limited for plugins containing resources that are in use (the CryEngine usage of those objects needs to be fully cleaned up beforehand).
* ```pm_reload <relative dll path>```
  Reload a specific plugin using its path
* ```pm_reloadall```
  Reload all plugins
* ```pm_delay <filter> <type> <amount> <commands...>``` Delays a command
  * Filter to group delays (string)
  * Type (number)
    * 1 frames
    * 2 seconds
  * Amount in seconds or frames (number)
  * Any number of commands can follow (you can even nest delays)
* ```pm_delaycancel <filter>``` Cancels delayed commands
  * Filter delayed group to cancel (string)