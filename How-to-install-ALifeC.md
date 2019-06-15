It is required to meet some pre-requisites in order to make the framework run properly:
1. Java Development Kit (>=12)
2. Mingw (only relevant for Windows platform)

### Installing Java Development Kit

The platform only supports:
* Oracle JVM
* Open JDK

So please follow the installation instruction for your current platform.

Ensure that JAVA_HOME is set properly.

### Installing Mingw on windows
Web Site for 64 bit: https://mingw-w64.org/

MinGW will provide C++ compiler for windows. 

Enable the packages: mingw32-gcc-g++.bin

Update the PATH environment variable to point to folder <mingw inst dir/bin>:
For example:
if you installed MinGW in C:\MinGW\bin so you will need to add the following:
C:\MinGW\bin;

