# Build Marscoin for Linux (Full Build including QT GUI) using Ubuntu 20

Using Ubuntu Ubuntu 20.04.1 LTS 64bit 

## 1. Update OS

    sudo apt-get update
    sudo apt-get upgrade

## 2. Set up Build Environment

Set up core Linux tools

    sudo apt-get install git build-essential pkg-config autoconf automake libtool libboost-all-dev

## 3. Get dependencies support

BerkleyDb dependency - Unfortunately for Ubuntu 20 the previous available apt-repository ppa:bitcoin/bitcoin does not have packages available. However, we can compile them ourselves quite easily:

    wget http://download.oracle.com/berkeley-db/db-4.8.30.zip
    unzip db-4.8.30.zip
    cd db-4.8.30
    cd build_unix/
    ../dist/configure --prefix=/usr/local --enable-cxx
    make
    make install
    
If you run into this error
    
    atomic.h:179:19: error: definition of 
    
Fix it with 

    sed -i 's/__atomic_compare_exchange/__atomic_compare_exchange_db/g' ../dbinc/atomic.h

The second dependency we have to make sure is installed are the boost libraries. (Unfortunately  apt-get install libboost-all-dev won't work as the latest Ubuntu version is not compatible). Download and compile a compatible version like this:

    wget http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.gz
    tar -xvf boost_1_58_0.tar.gz
    cd boost_1_58_0
    ./bootstrap.sh
    ./b2 --with=all
    ./b2 install

### Boost Compile Issues
Note: If, during the compile of `marscoin` you come across boost error messages in particular towards the end, check your installed boost version:

    cat /usr/include/boost/version.hpp | grep "BOOST_LIB_VERSION"
    
You may have to autoremove any installed version

    sudo apt-get autoremove libboostx.yz-dev
    sudo apt-get autoremove libboost-all-dev

After that, run configure with explicitly pointing to boost `./configure --with-boost=/your/path/boost_1_58_0/boost --with-boost-libdir=/your/path/boost_1_58_0/stage/lib` - see step 5

## 4. Checkout the Marscoin repo

    git clone https://github.com/marscoin/marscoin.git
    cd ./marscoin


## 5. Build Marscoin!

    ./autogen.sh
    ./configure --with-boost=/your/path/boost_1_58_0/boost --with-boost-libdir=/your/path/boost_1_58_0/stage/lib
    make

This will build the `marscoind` node, the `marscoin-cli` command line interface and `marscoin-tx`.

If compiling fails due to

    error: cannot convert ‘const CBigNum*’ to ‘const BIGNUM*’
    
then the installed libssl library does not match. Try this:

The solution

Edit this file /etc/apt/sources.list and add this line to the end of it.
    sudo apt-get remove libssl-dev

Set your repository list to point

    deb http://security.ubuntu.com/ubuntu bionic-security main

After that run: (Then do sudo apt-get update to download the packages)

    sudo apt update && apt-cache policy libssl1.0-dev


Finally,

    sudo apt-get install libssl1.0-dev
    
When complete, type 
    
    sudo apt-mark hold libssl-dev 
    
to make the package to not upgrade in the future.

Switch back your sources
Do a sudo apt-get update and sudo apt-get upgrade and make sure it doesn't try and install libssl-dev (it will say it has been kept back)

Now run make again


# Building the QT GUI client

## 1. Get the necessary modules/components

    sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev 
    protobuf-compiler

## 2. Re-configure to support GUI client build 

    ./configure --with-gui=qt5
    make



Helpful Links:
* https://askubuntu.com/questions/397939/how-to-uninstall-boost-1-49-and-install-boost-1-54-in-ubuntu
* https://github.com/reddcoin-project/reddcoin/issues/103
