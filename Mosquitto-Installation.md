**Windows**:

Download Binary from https://mosquitto.org/

Don´to forget about the dependencies: http://slproweb.com/products/Win32OpenSSL.html - install Win32 OpenSSL vXXXX Light, copy libeay32.dll ssleay32.dll to mosquitto
ftp://sources.redhat.com/pub/pthreads-win32/dll-latest/dll/x86/ - copy pthreadVC2.dll to mosquitto folder

reinstall mosquitto to include dlls

If necessary, install Visual C++ para  Visual Studio 2015. https://www.microsoft.com/fr-fr/download/details.aspx?id=48145

If there is a problem with Windows 10 latest update, go to http://www.steves-internet-guide.com/downloads/ and download the zip file. Unzip and place the files on mosquitto folder (on C:/x86). Uninstall mosquitto and install it again.

Go to Services on Windows to disable automatic launch.

Use cmd and go to mosquitto folder on x86. Type "mosquitto -h" for help.