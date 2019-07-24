## Current Issues

Attempting to build dev-1.5.4 using Mac mini running MACOS Sierra.

1. Cannot install older QT5 version on Mac; using latest version that Homebrew installs
1. Using Boost 1.59 which is throwing tons of warnings but compiles; looking to replace with 1.60.  (Latest is 1.70 which fails)
1. ./configure runs but make is failing due to older G++ compiler that cannot run C++11.  Cannot figure out how to reference g++-9 instead.  I made several edits to the makefile to use direct references but that didn't work.  Also tried alias g++=g++-9 but that also didn't work.

# Mac Install Instructions

## Install Homebrew https://brew.sh/

## Install dependencies including older Berkeley-db and newer gcc / g++ (than what is in XCode)

    brew install gcc autoconf automake libtool berkeley-db@4 boost miniupnpc openssl pkg-config protobuf qt

## Alias new gcc (since QT5 newest requires C++11 support)

    alias gcc='gcc-9'

    alias g++='g++-9 -std=c++11'

## Manually edit Makefiles (in root and /src) to use gcc-9 and g++-9

Removed -Qunused-arguments from Makefiles (in root and /src)


## Set Build Flags

    export LDFLAGS="-L/usr/local/opt/qt/lib -L/usr/local/opt/openssl/lib -L/usr/local/opt/boost@1.59/lib"

    export CPPFLAGS="-I/usr/local/opt/qt/include -I/usr/local/opt/openssl/include -I/usr/local/opt/boost@1.59/include"


## Configure and Make

    ./configure

    make
