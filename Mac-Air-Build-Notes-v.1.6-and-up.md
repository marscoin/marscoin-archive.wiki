# Build Marscoin for macOS (Full Build including Qt GUI)

This guide details building Marscoin on macOS, including the Qt graphical user interface. It assumes you have a working macOS system with Xcode and Homebrew installed.

Supported Versions: This guide targets recent macOS versions (macOS Sonoma and later are recommended) and uses Homebrew to manage dependencies. The Boost version is less critical but should be at least 1.49 to avoid symbol visibility issues, while Qt should be Qt 5.

## 1. Install Dependencies with Homebrew
Homebrew simplifies dependency management. Open your terminal and run:

    brew update
    brew install boost qt@5 openssl@3


This installs the required Boost, Qt 5, and OpenSSL 3 libraries. Homebrew may automatically upgrade existing formulae. If you encounter errors during installation, consult the Homebrew troubleshooting documentation.

## Manual OpenSSL 1.1.1f Installation (For compatibility with older Marscoin versions)

If using a very old Marscoin version, the Homebrew openssl may not be compatible. In this case, manually install OpenSSL 1.1.1f:
Download: Download OpenSSL 1.1.1f (or a compatible version) from the official OpenSSL website: [https://www.openssl.org/source/](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.openssl.org%2Fsource%2F) (Find a suitable 1.1.x version; 1.1.1f is used as an example).

Extract: Extract the downloaded archive:

    tar -xvf openssl-1.1.1f.tar.gz
    cd openssl-1.1.1f

Configure and Build: Configure and build OpenSSL with the following commands (adjust paths as needed):

    ./config --prefix=/usr/local/openssl-1.1.1 --openssldir=/usr/local/openssl-1.1.1
    make
    sudo make install

Download Boost: 

    brew install boost@1.76

If boost@1.76 from Homebrew fails, download a compatible Boost version (e.g., 1.74 or 1.76) manually from the Boost website: [https://www.boost.org/users/download/](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.boost.org%2Fusers%2Fdownload%2F)

Build Boost: Extract the Boost archive. Then, in the Boost directory, run:

    ./bootstrap.sh
    ./b2 install --prefix=/usr/local/boost-1.76 # Adjust version and path as needed

Set Environment Variables: Set the necessary environment variables:

    export OPENSSL_ROOT_DIR=/usr/local/openssl-1.1.1
    export OPENSSL_INCLUDE_DIR=$OPENSSL_ROOT_DIR/include
    export OPENSSL_LIB_DIR=$OPENSSL_ROOT_DIR/lib
    export PATH=$OPENSSL_ROOT_DIR/bin:$PATH
    export BOOST_ROOT=/usr/local/boost-1.76 #Path from manual Boost install
    export BOOST_LIBRARYDIR=$BOOST_ROOT/lib
    export BOOST_INCLUDEDIR=$BOOST_ROOT/include


## 2. Checkout the Marscoin Repository
Clone the Marscoin repository from GitHub:

    git clone https://github.com/marscoin/marscoin.git
    cd marscoin

## 3. Select Marscoin Version
Switch to the desired Marscoin branch (replace master-1.6.5 with your target branch). It's highly recommended to use the latest stable release branch.

    git checkout master-1.6.5  # Or the latest stable branch

## 4. Configure and Build Marscoin
Run the following commands to configure and build Marscoin. Note the use of --with-boost and --with-openssl options to point to the correct Homebrew installations:

    ./autogen.sh
    ./configure --with-boost=$(brew --prefix boost) --with-openssl=$(brew --prefix openssl@3)
    make

alternatively:

    ./autogen.sh
    ./configure --with-boost=$BOOST_ROOT --with-boost-libdir=$BOOST_LIBRARYDIR --with-openssl=/usr/local/openssl-1.1.1 CPPFLAGS="-I/usr/local/openssl-1.1.1/include" LDFLAGS="-L/usr/local/openssl-1.1.1/
    make

The make command compiles marscoind, marscoin-cli, marscoin-tx, and the marscoin-qt GUI. The build process might take some time depending on your system's speed and the number of cores. You may see warnings during compilation; carefully review any errors.

## 5. Create the Data Directory and marscoin.conf
Marscoin needs a data directory to store its blockchain and other data. Create a directory and configuration file (replace /Users/youruser/.marscoin with your preferred location):

    mkdir -p /Users/youruser/.marscoin

Create the /Users/youruser/.marscoin/marscoin.conf file using your favorite text editor (e.g., vi, nano, TextEdit). Add at least the following lines, replacing the password with a strong, unique one:

    rpcuser=marscoinrpc
    rpcpassword=YOUR_STRONG_PASSWORD

Set appropriate file permissions:

    chmod 700 /Users/youruser/.marscoin
    chmod 600 /Users/youruser/.marscoin/marscoin.conf

Important: The rpcuser and rpcpassword must not be the same. Ensure the data directory and marscoin.conf have the correct permissions to prevent security risks.

## 6. Run Marscoind
Finally, run the Marscoin daemon:

    ./src/marscoind -datadir=/Users/novalis78/.marscoin


If everything is configured correctly, Marscoind should start synchronizing the blockchain. Refer to the official Marscoin documentation for further instructions on running and using the node and wallet. If you encounter issues running the node, review the marscoin.conf file and consult the Marscoin troubleshooting resources for further assistance.
