C++ Integration
===============
Follow these steps to integrate the Plugin SDK into your GameDLL.

Repository Setup
----------------
* Clone the repository to your local machine to your Code directory e.g. ```C:\cryengine3_3.4.0\Code```.
* Use a github UI version like [Github for Windows](http://windows.github.com/)
* or if you already have git installed

```
    git clone https://github.com/hendrikp/Plugin_SDK.git
```

Compiler Settings
-----------------
* Open the Solution CryEngine_GameCodeOnly.sln
* Open CryGame Properties
* Set the Dropdowns to All Configurations, All Platforms
* Add to C/C++ -> General -> Additional Include Directories:

```
    ;$(SolutionDir)..\Plugin_SDK\inc
```

* Apply those properties and close the dialog

Modify CryEngine GameDLL Source Files
-------------------------------------
* Inside the CryGame project (Solution Explorer)
  open the following file: "Startup Files / GameStartup.cpp"
* Add behind the existing includes the following:

```C++
    #include <IPluginManager_impl.h>
```

* Find the function CGameStartup::Init
* Add in the middle of the function (before ```REGISTER_COMMAND("g_loadMod", RequestLoadMod,VF_NULL,"");```) the following:

```C++
	PluginManager::InitPluginManager(startupParams);
	PluginManager::InitPluginsBeforeFramework();
    REGISTER_COMMAND("g_loadMod", RequestLoadMod,VF_NULL,""); // <--
```

* Add at the end of the function (before ```return pOut;```) the following:

```C++
    PluginManager::InitPluginsLast();
    return pOut; // <--
```

* Replace the line **(its important you don't add semicolons or braces)**

```C++
    LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam)
```

* with the following (ignore all intellisense warnings it fails for macros):

```C++
PLUGIN_SDK_WINPROC_INJECTOR(LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam))
```

* starting with FreeSDK 3.4.5 add:

```C++
PLUGIN_SDK_WINPROC_INJECTOR(LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam))
{
    static int m_lastMoveX = 0;
    static int m_lastMoveY = 0;
```

* Inside the CryGame project (Solution Explorer)
  open the following file: "Game Files / Game.cpp"
* Add behind the existing includes the following:

```C++
    #include <IPluginManager_impl.h>
```

* Find the function CGame::RegisterGameFlowNodes
* Add at the end of the function the following:

```C++
        PluginManager::RegisterPluginFlownodes();
    } // <--
```