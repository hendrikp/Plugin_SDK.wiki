The code here is a sample based on:
* [Plugin_D3D](https://github.com/hendrikp/Plugin_D3D)
* [Plugin_Videoplayer](https://github.com/hendrikp/Plugin_Videoplayer) (Optionally uses Plugin_D3D)

Realizing Plugin dependencies
-----------------------------
The Plugin SDK can handle dependencies for you, but you need to define some functions.

* Define a ```gD3DSystem``` pointer of the concrete interface in your plugin class
  * initialize this pointer with ```NULL``` in the constructor

* Check Dependencies function (also declare it in your class)
  * Optional: if the required plugin is optional
  * Please note the difference between safeGet and safeUse, one does add a reference. For Check we don't want that, so we use ```safeGetPluginConcreteInterface```.
    
```C++
   bool CPluginSample::CheckDependencies() const
   {
       bool bRet = CPluginBase::CheckDependencies();

       if( bRet )
       {
           bRet = PluginManager::safeGetPluginConcreteInterface<D3DPlugin::IPluginD3D*>( "D3D" );
       }

       return bRet;
   }
```

* Cleanup Function (also declare it in your class)

```C++
    bool CPluginSample::Release( bool bForce )
    {
        bool bRet = true;

        if ( !m_bCanUnload )
        {
            // Should be called while Game is still active otherwise there might be leaks/problems
            bRet = CPluginBase::Release( bForce );

            if ( bRet )
            {
                // TODO: Do your own cleanups here

                if ( gD3DSystem )
                {
                    PluginManager::safeReleasePlugin( "D3D", gD3DSystem );
                }

                // Cleanup like this always (since the class is static its cleaned up when the dll is unloaded)
                gPluginManager->UnloadPlugin( GetName() );

                // Allow Plugin Manager garbage collector to unload this plugin
                AllowDllUnload();
            }
        }

        return bRet;
    };
```

* Initialize Dependencies Function (also declare it in your class)

```C++
	bool CPluginSample::InitDependencies()
	{
	   if ( gEnv && gEnv->pSystem && !gEnv->pSystem->IsQuitting() && gVideoplayerSystem )
	   {
	        gD3DSystem = PluginManager::safeUsePluginConcreteInterface<D3DPlugin::IPluginD3D*>( "D3D" );
	
	    	// TODO: Do initializations depending on dependencies here
	    }
	
	    return CPluginBase::InitDependencies();
	}
```
