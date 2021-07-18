# Mac Install Instructions

## Install Homebrew https://brew.sh/

## Install dependencies including older Berkeley-db and newer gcc / g++ (than what is in XCode)

    brew install gcc autoconf automake libtool berkeley-db@4 boost@1.60 miniupnpc openssl pkg-config protobuf qt5


## OpenSSL 1.1 support

    export LDFLAGS=-L/usr/local/opt/openssl@1.1/lib

    export CPPFLAGS=-I/usr/local/opt/openssl@1.1/include


## Alias new gcc (since QT5 newest requires C++11 support)

    alias gcc='gcc-9'

    alias g++='g++-9 -std=c++11'

## Set Build Flags

    export CXXFLAGS=-std=c++11

    export PKG_CONFIG_PATH="/usr/local/opt/qt/lib/pkgconfig"

    export LDFLAGS="-L/usr/local/opt/berkeley-db@4/lib -L/usr/local/opt/qt/lib -L/usr/local/opt/openssl/lib -L/usr/local/opt/boost@1.60/lib"

    export CPPFLAGS="-I/usr/local/opt/berkeley-db@4/include -I/usr/local/opt/qt/include -I/usr/local/opt/openssl/include -I/usr/local/opt/boost@1.60/include"

## Clone and cd into repo

    git clone https://github.com/marscoin/marscoin/
    cd marscoin

## Run Autogen

    ./autogen.sh

## Configure and Make
    
Version 1.6 requires boost 1.60: 

    brew install boost@1.60 
    (brew edit boost@1.60 and comment "disable" line)

    ./configure --with-boost=/usr/local/opt/boost@1.60

    make

## Create DMG for distribution

You will need a working py-appscript

    sudo easy_install appscript 
 
or
 
    brew install python@2
    pip install appscript

Now you can run:

    make deploy