![Plugin SDK](http://hendrikp.github.com/Plugin_SDK/images/PluginSDK_Logo_Inverted.png)

Plugin System and Wizard for CryEngine
--------------------------------------
Purpose of the Plugin SDK is to automatically load Plugins without modifying the GameDll. Developers can use the Wizard to save time when setting up Plugin projects.

Download
--------
* [On Bintray](https://bintray.com/pkg/show/general/hendrikpolczyn/CryEngine-Plugins/Plugin_SDK)

Available Plugins
-----------------
* [Plugin_Videoplayer](https://github.com/hendrikp/Plugin_Videoplayer) - Videoplayer for 2D screen and 3D objects using WebM format
* [Plugin_Shroud](https://github.com/xulture/Plugin_Shroud) - Cloth simulation plugin for [Shroud by CloakWorks](http://www.cloak-works.com)
* [CoherentUI](https://github.com/CoherentLabs/CoherentUI_CryEngine3) - User Interface middleware for games (Game developers and UI artists can use standard modern HTML, CSS, and JavaScript to create game interface and interaction) from [Coherent Labs](http://coherent-labs.com/)
* [Blue's OculusRift_Plugin](http://www.crydev.net/viewtopic.php?f=311&t=118395) - Support for Headtracking, barrel distortion
* [CryVR - Wii Devices](https://github.com/lefevren/Plugin_WiiDevices) - Support for Wiimote / motion plus, Nunchuk, Balance Board, Classic and Guitar Hero controller
  * [CryVR - One Euro Filter](https://github.com/lefevren/Plugin_OneEuro) - Smoothes input of controllers
* [Plugin_OSC](https://github.com/hendrikp/Plugin_OSC) - [Open Sound Control](http://opensoundcontrol.org/) protocol support for integrating external applications / sound hardware
* [Plugin_Flite](https://github.com/hendrikp/Plugin_Flite) - Provides Speech synthesis/Lipsync
* [Plugin_Animation](https://github.com/hendrikp/Plugin_Animation) - Provides Bone Control/Morph Control/Lipsync
* [Plugin_D3D](https://github.com/hendrikp/Plugin_D3D) - Exposes Direct3D 9 and 11 functionality, also access to the renderthread
* [Plugin_Crash](https://github.com/hendrikp/Plugin_Crash) - Crashes the process and serves as sample plugin
* [Plugin_Joystick](https://github.com/hendrikp/Plugin_Joystick) - Adds Joystick as Flownode Input node - Ported from FGPS
* [Plugin_VariousStuff](https://github.com/hendrikp/Plugin_VariousStuff) - Various Stuff from Tutorial Series (ValueChannel, ValueTransform, TCP)
* [Plugin_Camera](https://github.com/hendrikp/Plugin_Camera) - Advanced configurable camera system (Third Person, Stategy/Top, Side-Scroller, Static, whatever)
* [CryServer](http://www.crydev.net/viewtopic.php?f=311&t=116799) - MySQL, CURL integration

If you miss a Flownode from FGPS in this list then it is probably already in the normal CryEngine, if not then it can be ported easily using the Plugin SDK.

If you developed a new Plugin or are in the progress of creating one then let me know so I can list it here or include it in the Webinstaller.

Work in Progress Plugins
------------------------
* [CryMono](http://crymono.inkdev.net/) - Brings the power of .NET into the world of CryEngine
* [MumbleLink](http://www.crydev.net/viewtopic.php?f=314&t=119172) - VoIP using 3D positional player data
* [AwesomiumForCryEngine3](https://github.com/darman96/AwesomiumForCryEngine3) - Create HTML5 UIs or simply surf the web ingame
* [batigol's OculusRift_Plugin](http://www.crydev.net/viewtopic.php?f=311&t=113549) - Support for Headtracking

Those plugins require additional work and are either not released as binary or require further configuration in the form of source code modifications.

More cool CryEngine projects
----------------------------
* [CryBlend](https://github.com/travnick/CryBlend) - Blender Exporter
* [SoftCry](https://github.com/Schlechtwetterfront/softcry) - Softimage Exporter
* [Oohh](https://github.com/CapsAdmin/oohh) - Advanced Lua scripting, featuring various builtin libraries (like Garry's Mod)
* [Minimal CryGame.dll](https://code.google.com/p/bare-minimum-cryengine3) - Minimal CryGame implementation
* [Toolbox](https://github.com/inkdev/Toolbox) - Custom Sandbox Editor

Also Read
---------
* [Plugin SDK Readme](https://github.com/hendrikp/Plugin_SDK/blob/master/readme.md)
* The Readme of the Plugin you need help to

Feature Requests/Bug Reports
----------------------------
* [Wishes / Issues](https://github.com/hendrikp/Plugin_SDK/issues)
