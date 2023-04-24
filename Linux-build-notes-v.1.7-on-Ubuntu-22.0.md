# Build Marscoin for Linux (Full Build including QT GUI) using Ubuntu 22

Using Ubuntu 22 LTS 64bit

Supports OpenSSL v.1.1.1 and Boost v.1.71+

## 1. Update OS

    sudo apt-get update
    sudo apt-get upgrade

## 2. Set up Build Environment

Set up core Linux tools

    sudo apt-get install git build-essential pkg-config autoconf automake libtool libboost-all-dev libssl-dev


## 3. Checkout the Marscoin repo

    git clone https://github.com/marscoin/marscoin.git
    cd ./marscoin

## 4. Switch to the latest Marscoin version

    git checkout master-1.7

## 5. Build Marscoin!

    ./autogen.sh
    ./configure
    make

This will build the `marscoind` node, the `marscoin-cli` command line interface and `marscoin-tx`.