# Mac Install Instructions

## Install Homebrew https://brew.sh/

## Install dependencies including older Berkeley-db and newer gcc / g++ (than what is in XCode)

    brew install gcc autoconf automake libtool berkeley-db@4 boost miniupnpc openssl pkg-config protobuf qt5


## OpenSSL 1.1 support

    export LDFLAGS=-L/usr/local/opt/openssl@1.1/lib

    export CPPFLAGS=-I/usr/local/opt/openssl@1.1/include


## Clone and cd into repo

    git clone https://github.com/marscoin/marscoin/
    cd marscoin

## Run Autogen

    ./autogen.sh

## Configure and Make
    
Version 1.6 requires boost 1.60+

If using custom Boost, get from https://www.boost.org/users/history/version_1_70_0.html and do the following:

    sudo ./bootstrap.sh
    sudo ./b2 toolset=clang cxxflags="-stdlib=libc++ -std=c++11" linkflags="-stdlib=libc++ -std=c++11" 
    ./b2 install --prefix=/usr/local/opt

    cd ..
    ./configure --with-boost=/usr/local/opt/boost@1.70
    make

Otherwise, if using latest Boost via "brew install boost":

    CPPFLAGS="$CPPFLAGS -DMAC_OSX -std=c++11 -std=gnu++11 -DBOOST_NO_CXX11_SCOPED_ENUMS"

    ./configure
    make

## Create DMG for distribution

You will need a working py-appscript

    sudo easy_install appscript 
 
or
 
    brew install python@2
    pip install appscript

Now you can run:

    make deploy