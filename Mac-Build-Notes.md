## Current Issues

Attempting to build dev-1.5.4 using Mac mini running MACOS Sierra.

1. Cannot install older QT5 version on Mac; using latest version that Homebrew installs
1. ./configure runs but make is failing due to older G++ compiler that cannot run C++11.  Cannot figure out how to reference g++-9 instead.  I made several edits to the makefile to use direct references but that didn't work.  Also tried alias g++=g++-9 but that also didn't work.

# Mac Install Instructions

## Install Homebrew https://brew.sh/

## Install dependencies including older Berkeley-db and newer gcc / g++ (than what is in XCode)

    brew install gcc autoconf automake libtool berkeley-db@4 boost@1.60 miniupnpc openssl pkg-config protobuf qt

## Alias new gcc (since QT5 newest requires C++11 support)

    alias gcc='gcc-9'

    alias g++='g++-9 -std=c++11'

## Set Build Flags

    export CXXFLAGS=-std=c++11

    export PKG_CONFIG_PATH="/usr/local/opt/qt/lib/pkgconfig"

    export LDFLAGS="-L/usr/local/opt/berkeley-db@4/lib -L/usr/local/opt/qt/lib -L/usr/local/opt/openssl/lib -L/usr/local/opt/boost@1.60/lib"

    export CPPFLAGS="-I/usr/local/opt/berkeley-db@4/include -I/usr/local/opt/qt/include -I/usr/local/opt/openssl/include -I/usr/local/opt/boost@1.60/include"

## Run Autogen

   ./autogen.sh

## Configure and Make

    ./configure --with-boost=/usr/local/opt/boost@1.60

    make
