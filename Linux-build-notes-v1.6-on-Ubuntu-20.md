# Build Marscoin for Linux (Full Build including QT GUI) using Ubuntu 20

Using Ubuntu 20.04 LTS 64bit

Supports OpenSSL v.1.1.1 and Boost v.1.70+

## 1. Update OS

    sudo apt-get update
    sudo apt-get upgrade

## 2. Set up Build Environment

Set up core Linux tools

    sudo apt-get install git build-essential pkg-config autoconf automake libtool libboost-all-dev

## 3. Checkout the Marscoin repo

    git clone https://github.com/marscoin/marscoin.git
    cd ./marscoin

## 4. Switch to the latest Marscoin version

    git checkout master-1.6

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

