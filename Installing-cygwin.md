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
    * Search for yaml -> choose both items in the Libs directory
    * Search for make -> it is in the Dev dropdown
    * search for m4 -> it is in the Interpreters dropdown
    * search for git -> the first one in Devel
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

# Adding to your PATH
In order to run the programs we are writing, we must add to our PATH the location of all of the cygwin libraries. 

1. Click the start button -> Right click on Computer -> Click Properties
2. Click on Advanced System Settings on the left tab
3. Click the Environment Variables Button near the bottom
4. In the second box, labelled System Variables, scroll down to Path
5. When Path is highlighted in blue click the edit button
6. You are going to have to add the path to the cygwin/bin directory to the variable value field
    * Assuming you followed all of the steps above the same, you should have a cygwin folder in your root C: directory. (mine was called cygwin64)
    * Before adding the path, add a semicolon as the last character to the current path (unless the last character already is one)
    * Add the path C:\cygwin64\bin to the end of that value
    * Click ok

# Cloning the repo
In cygwin - run the following lines
```bash
$ cd /cygdrive/c/Users/USERNAME/Documents
$ git clone https://github.com/zb1391/index.git
$ cd index
$ git checkout develop
$ git pull
```
You will then have an up to date version of the code