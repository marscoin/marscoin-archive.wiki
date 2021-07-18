# Build Marscoin for Windows (Full Build including QT) using Ubuntu 18.04

Using Ubuntu 18.04 LTS - VM on Digital Ocean

## 1. Set up Build Environment

Set up core Linux tools

    sudo apt install git build-essential pkg-config autoconf libtool libboost-all-dev libssl-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

Set up Windows-specific Build Tools

    sudo apt install g++-mingw-w64-i686 mingw-w64-i686-dev g++-mingw-w64-x86-64 mingw-w64-x86-64-dev 

## 2. Clone Marscoin repo

    git clone https://github.com/marscoin/marscoin.git

## 3. Build Dependencies



    cd depends

    make HOST=x86_64-w64-mingw32 -j4

## 4. Build Marscoin

    cd ..

    ./autogen.sh

    ./configure --prefix=`pwd`/depends/x86_64-w64-mingw32

    make

    strip src/marscoind.exe

    strip src/marscoin-cli.exe

    strip src/qt/marscoin-qt.exe
