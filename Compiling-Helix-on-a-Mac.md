# Compiling Helix on a Mac

This is a simple guide to getting up and running with Helix on a mac.

1 Update your version of OSX to El Capitan (10.11)

1 Ensure that you have the latest XCode installed.  Also include the command line utilities with
    xcode-select --install

1 Install Homebrew from http://brew.sh/

1 Install wget by using homebrew:
    brew install wget

1 Install unixodbc by using homebrew:
    brew install unixodbc

1 Setup dev folder structure:
    dev/
    dev/3rdParty

1 Inside dev/3rdParty download qooxdoo with:
    wget http://downloads.sourceforge.net/qooxdoo/qooxdoo-5.0.1-sdk.zip

1 Unzip qooxdoo

1 Clone SLib from github into 3rdParty
    git clone git@github.com:smc314/SLib.git

1 In dev/3rdParty/slib/src run
    make -f Makefile.mac clean all install

1 Clone helix from github into dev/
    git clone git@github.com:smc314/helix.git

1 In dev/helix/server/c/ create a bin directory and then run "make"
    mkdir -p dev/helix/server/c/bin
    cd dev/helix/server/c/
    make

This will get a basic helix server up and running.  To use helix to develop your own applications, create a distribution by running "make" in the root helix directory:
    cd dev/helix
    make

This will create a distribution tar-ball with everything that your project will need from Helix.
