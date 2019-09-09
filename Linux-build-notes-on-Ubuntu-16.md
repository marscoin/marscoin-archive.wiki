# Build Marscoin for Linux (Full Build including QT GUI) using Ubuntu 16

Using Ubuntu 16.04.6 LTS 64bit - VM on Digital Ocean

## 1. Update OS

    sudo apt-get update
    sudo apt-get upgrade

## 3. Set up Build Environment

Set up core Linux tools

    sudo apt-get install git build-essential pkg-config autoconf automake libtool libboost-all-dev

## 4. Get dependencies support

    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
    sudo apt-get install libdb4.8-dev libdb4.8++-dev


## 5. Checkout the Marscoin repo

    git clone https://github.com/marscoin/marscoin.git
    cd ./marscoin

## 6. Switch to the latest Marscoin version

    git checkout dev-1.5.4-build

## 7. Build Marscoin!

    ./autogen.sh
    ./configure
    make





