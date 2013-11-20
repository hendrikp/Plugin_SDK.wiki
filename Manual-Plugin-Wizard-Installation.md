An installer is also available, but if you run into problems follow these steps.

Visual Studio 2013
------------------
* Copy first the files from the vc10 directory then replace them with the files from the vc13 directory
* Then proceed with the Visual Studio 2010 guide (copy the 3 files to ```Documents\Visual Studio 2013\Wizards\PluginWizard``` instead of the VC2010 path)

Visual Studio 2012
------------------
* Copy first the files from the vc10 directory then replace them with the files from the vc12 directory
* Then proceed with the Visual Studio 2010 guide (copy the 3 files to ```Documents\Visual Studio 2012\Wizards\PluginWizard``` instead of the VC2010 path)

Visual Studio 2010
------------------
* Copy the following 3 files to ```Documents\Visual Studio 2010\Wizards\PluginWizard```
  * PluginWizard.vsz
  * PluginWizard.vsdir
  * PluginWizard.ico

* Open the file "PluginWizard.vsz" with a text editor
  * Fix the path so it points to your Plugin SDK Wizard installation directory 
    ```Param="ABSOLUTE_PATH = C:\cryengine3_3.4.0\Code\Plugin_SDK\wizard\vc10"```
  * It is extremly important that you save this file with Windows Line Endings
    if you are not sure use Notepad.exe to check if the line endings are correct. (otherwise the wizard won't work)

* The Wizard should now work, please note the following things (otherwise the wizard won't work)
  * the project name shouldn't contain "Plugin" as this will be added automatically
  * untick the checkbox to create solution directory
  * only create projects in the Code directory e.g. ```C:\cryengine3_3.4.0\Code```