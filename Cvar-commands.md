* ```pm_list```<br/>
  List one info row for all plugins
* ```pm_listsi```<br/>
  List all registered static interfaces
* ```pm_dump <name>```<br/>
  Dump info on a specific plugins
* ```pm_dumpall```<br/>
  Dump info on all plugins
* ```pm_delay <filter> <type> <amount> <commands...>```<br/>
  Delays a command
  * Filter to group delays (string)
  * Type (number)
    * 1 frames
    * 2 seconds
  * Amount in seconds or frames (number)
  * Any number of commands can follow (you can even nest delays)
* ```pm_delaycancel <filter>```<br/>
  Cancels delayed commands
  * Filter delayed group to cancel (string)

## Dangerous Commands (only for test purposes)
Works only limited for plugins containing resources that are in use (the CryEngine usage of those objects needs to be fully cleaned up beforehand). At the moment this wont work at all for Plugins registering Flownodes, Game Objects, Game Rules, Listeners and other stuff that can't be unregistered in CryEngine. If it works then you were very lucky.

* ```pm_unload <name>```<br/>
  Unload a specific plugin using its name.
* ```pm_unloadall```<br/>
  Unload all plugins with the exception of the plugin manager.
* ```pm_reload <relative dll path>```<br/>
  Reload a specific plugin using its path (Not dangerous if Plugin was not loaded before)
* ```pm_reloadall```<br/>
  Reload all plugins