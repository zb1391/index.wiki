# Cygwin
We need to install Cygwin on our windows machines. This program simulates a Unix shell and provides access to Unix Libraries (like Check and POSIX libraries)

## What is Check?
Check is a library for writing unit tests in C (the language we are using for the Windows client). There will be a wiki page designated for setting up and creating a check test soon!

## What are POSIX libraries?
POSIX libraries are required for using pthreads - the Unix Implementation of writing multithreaded applications. Cygwin is supposed to allow us to use this functionality.


# Installing Cygwin
This process takes a little bit of time to download and install.

1. Download Cygwin -> visit https://cygwin.com/install.html and choose the proper type (x86 for 32-bit machines, x64 for 64 bit machines)
2. Run the setup.exe file you downloaded
    * Choose Install from Internet
    * Keep the root directory as is
    * Leave the local package directory as is
    * Choose direct connection
    * Choose a mirror (i found cygwin.mirror.constant.com to be fastest)
3. Now you will be on the Package Manager. At any time you need to install more packages for cygwin environment, just run the setup.exe and proceed to this step. Here we will install some packages for our environment. I found it easier to use the search bar at the top to filter for packages.
    * Search for Check -> it is in the Devel dropdown
    * Search for binutils -> it is in the Devel dropdown
    * Search for cmake -> in the Devel dropdown choose cmake and cmake-gui
    * Search for gcc -> in Devel choose
        * cygwin32-gcc-core
        * cygwin-gcc-g++
        * gcc-core
        * gcc-g++
    * Search for make -> it is in the Dev dropdown
    * search for m4 -> it is in the Interpreters dropdown
4. Click Next and it should install everything for you.
5. Now you can launch cygwin!

# Access your C: Drive
cygwin uses Linux commands to navigate
```
ls       # shows whats in your current directory
cd <dir> # change to directory <dir>
cd ..    # go to directory above
cd -     # go to last visited directory
```
you can access your C: Drive by running
```
cd /cygdrive/c
````
you can access your Documents folder with 
```
cd /cygdrive/c/Users/USERNAME/Documents
```