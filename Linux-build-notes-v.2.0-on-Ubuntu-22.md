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

## 4. Switch to the latest Marscoin version (if not by default)

    git checkout master-2.0 

## 5. Build Marscoin!

    ./autogen.sh
    ./configure
    make

This will build the `marscoind` node, the `marscoin-cli` command line interface and `marscoin-tx`.


## (Optional) Build DB4 Dependency

    wget http://download.oracle.com/berkeley-db/db-4.8.30.zip
    unzip db-4.8.30.zip
    cd db-4.8.30
    cd build_unix/
    ../dist/configure --prefix=/usr/local --enable-cxx
    make
    make install

and if needed

    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

When running into an atomic.h issue, apply this patch:

    sed -i 's/__atomic_compare_exchange/__atomic_compare_exchange_db/g' db-4.8.30.NC/dbinc/atomic.h

This installs DB4's lib in /usr/local/lib and headers in / usr/local/includes. You can also use [this script](https://github.com/bitcoin/bitcoin/blob/master/contrib/install_db4.sh) to install DB4.

# (Optional) unival build issue

Enter the /src/unival folder and build manually

    $ ./autogen.sh
    $ ./configure
    $ make

# (Optional) compile error: secp256k1_recovery.h: file not found

Install secp256k1 in subdirectory (/src/secp256k1) with:

    $ ./autogen.sh
    $ ./configure --enable-module-recovery
    $ make
    $ make check
    $ sudo make install

