New legacy plugin to drive Google Earth (GE).

![earthexplorer_panel_icon](https://user-images.githubusercontent.com/2537240/103002116-45612400-4526-11eb-98d1-3bfcf3ae00a8.png)

![5 panama](https://user-images.githubusercontent.com/2537240/102997817-d5e73680-451d-11eb-8b49-14fab9e753a3.jpg)

Allows control of the GE camera. The autopilot can be used. A sample GPX is included. This is a route through the new locks at the southern end of the Panama Canal.

**Install**

Install the plugin in the normal way for a legacy plugin.

**Extra requirements**

At the moment the Google Chrome Web Server extension is used to serve the KML files used by GE. Chrome is cross-platform and can be used on MacOSX, Linux and Windows.

* Install Google Chrome (if not already installed)
* Start Chrome
* Add the webserver extension
* Start the webserver. After this the Chrome Browser can be shut down. It does not have to be the default browser

On first starting to drive with EarthExplorer the files to link with GE are copied to the GetpPrivateApplicationDataLocation() directory. On Windows this will be similar to  **C:\ProgramData\opencpn\plugins\EarthExplorer_pi\data** . On Linux it will be like  **home/.opencpn/plugins/EarthExplorer_pi/data**.

If not already installed download and install Google Earth Pro. Not sure if the version available from Paul Higgins is compatible.

## Setting up

**Start the Chrome Web Server**. 
It displays with a button to choose the default folder. Select the GetpPrivateApplicationDataLocation() folder mentioned above.



