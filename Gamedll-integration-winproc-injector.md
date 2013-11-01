Modify CryEngine GameDLL Source Files
-------------------------------------
* Inside the CryGame/CryGameSDK project (Solution Explorer)
  open the following file: **"Startup Files / GameStartup.cpp"**

* Replace the line **(its important you don't add semicolons or braces)**

```C++
LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam)
```

* with the following (ignore all intellisense warnings it fails for macros):

```C++
PLUGIN_SDK_WINPROC_INJECTOR(LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam))
```

* if you have **FreeSDK 3.4.5** use instead:

```C++
PLUGIN_SDK_WINPROC_INJECTOR(LRESULT CALLBACK CGameStartup::WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam))
{
    static int m_lastMoveX = 0;
    static int m_lastMoveY = 0;
```

* starting from **FreeSDK 3.5.4** the window procedure method is named differently (**WndProcHndl** instead of **WndProc**):

```C++
LRESULT CALLBACK CGameStartup::WndProcHndl(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam)  
```
transforms to:  
```C++
PLUGIN_SDK_WINPROC_INJECTOR(LRESULT CALLBACK CGameStartup::WndProcHndl(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam))  
```

* (Needed for **FreeSDK 3.5.4** and above) Inside the CryGame project (Solution Explorer)
  open the following file: **"Startup Files / GameStartup.h"**
  
* Find the declaration of the ```WndProcHndl``` method:

```C++
#ifdef WIN32
	static LRESULT CALLBACK WndProcHndl(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
	LRESULT WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
	IBasicEventListener::EAction ProcessMessage(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
#endif
```

* Make the declaration block ```public```:

```C++
#ifdef WIN32
public: // <--
	static LRESULT CALLBACK WndProcHndl(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
	LRESULT WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
	IBasicEventListener::EAction ProcessMessage(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam);
private: // <--
#endif
```