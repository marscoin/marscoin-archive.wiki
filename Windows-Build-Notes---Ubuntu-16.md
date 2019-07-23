# Build Marscoin for Windows (Full Build including QT) using Ubuntu 16

Using Ubuntu 16.04.6 LTS - VM on Digital Ocean

## 1. Set up Build Environment

Set up core Linux tools

    sudo apt install git build-essential pkg-config autoreconf libtool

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
