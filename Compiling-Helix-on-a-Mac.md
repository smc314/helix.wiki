# Compiling Helix on a Mac

This is a simple guide to getting up and running with Helix on a mac.

* Update your version of OSX to El Capitan (10.11)
* Ensure that you have the latest XCode installed.  Also include the command line utilities with
    
      xcode-select --install
* Install Homebrew from http://brew.sh/
* Install wget by using homebrew:
    
      brew install wget
* Install unixodbc by using homebrew:
    
      brew install unixodbc
* Setup dev folder structure:
    
      dev/
      dev/3rdParty
* Inside dev/3rdParty download qooxdoo with:
    
      wget http://downloads.sourceforge.net/qooxdoo/qooxdoo-5.0.1-sdk.zip
* Unzip qooxdoo
* Clone SLib from github into 3rdParty
    
      git clone git@github.com:smc314/SLib.git
* In dev/3rdParty/slib/src run
    
      make -f Makefile.mac clean all install
* Clone helix from github into dev/
    
      git clone git@github.com:smc314/helix.git
* In dev/helix/server/c/ create a bin directory and then run "make"
    
      mkdir -p dev/helix/server/c/bin
      cd dev/helix/server/c/
      make


This will get a basic helix server up and running.  To use helix to develop your own applications, create a distribution by running "make" in the root helix directory:
    
      cd dev/helix
      make

This will create a distribution tar-ball with everything that your project will need from Helix.
