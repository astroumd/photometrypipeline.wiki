This installation uses Windows Subsystem for Linux with a Debian terminal. I recommend using Debian as it has ATLAS, and multiple AstrOmatic libraries as part of its package manager. ATLAS is notoriously difficult to install.

# Install Windows Dependencies

* Enable Windows Subsystem for Linux

![windows_features](https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/windows_features.jpg)

* Install the Debian terminal from the [Microsoft Store](https://www.microsoft.com/en-us/p/debian/9msvkqc78pk6?activetab=pivot:overviewtab)

* [Install VcXsrv](https://sourceforge.net/projects/vcxsrv/)

# Open and Configure VcXsrv

Open XLaunch, and configure as shown.

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/window_xlaunch_start.jpg" alt="windows_xlaunch_start" width="500"/>

![xlaunch settings](https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/window_xlaunch_settings_1.jpg)

![xlaunch settings](https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/window_xlaunch_settings_2.jpg)

![xlaunch settings](https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/window_xlaunch_settings_3.jpg)

![xlaunch settings](https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/window_xlaunch_settings_4.jpg)

### Recommended steps

* Save the configuration

* Place your config.xlaunch file in the Startup folder so that your X Server starts automatically

    * C:\Users\\**your_username**\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup

* Install Debian Dependencies
