# Build Marscoin for Linux (Full Build including QT GUI) using Ubuntu 16

Using Ubuntu 16.04.6 LTS 64bit - VM on Digital Ocean

## 1. Update OS

    sudo apt-get update
    sudo apt-get upgrade

## 2. Set up Build Environment

Set up core Linux tools

    sudo apt-get install git build-essential pkg-config autoconf automake libtool libboost-all-dev

## 3. Get dependencies support

    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
    sudo apt-get install libdb4.8-dev libdb4.8++-dev


## 4. Checkout the Marscoin repo

    git clone https://github.com/marscoin/marscoin.git
    cd ./marscoin

## 5. Switch to the latest Marscoin version

    git checkout dev-1.5.4-build

## 6. Build Marscoin!

    ./autogen.sh
    ./configure
    make

This will build the `marscoind` node, the `marscoin-cli` command line interface and `marscoin-tx`.

# Building the QT GUI client

## 1. Get the necessary modules/components

    sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev 
    protobuf-compiler

## 2. Re-configure to support GUI client build 

    ./configure --with-gui=qt5
    make

