# Build Marscoin's Windows stack using the MinGW approach

## 1. Set up MinGW

### 1.1 Install msys shell:
http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download
From MinGW installation manager -> All packages -> MSYS
mark the following for installation:
msys-base-bin
msys-autoconf-bin
msys-automake-bin
msys-libtool-bin

Make sure no mingw packages are checked for installation or present from a previous install. Only the above msys packages should be installed. Also make sure that msys-gcc and msys-w32api packages are not installed.

then click on Installation -> Apply changes

## 1.2 Install MinGW-builds project toolchain:

* Note 8.1.0 causes a problem with libpng, which is fixed in 8.2.0 (use if available), otherwise pull 7.3.0

For 32-bit download:
http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.3.0/threads-posix/dwarf/i686-4.9.2-release-posix-dwarf-rt_v3-rev1.7z/download
and unpack it to C:\

For 64-bit download:
http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/7.3.0/threads-posix/seh/x86_64-4.9.2-release-posix-seh-rt_v3-rev1.7z/download
and unpack it to C:\

### 1.3. Ensure that the desired toolchain's bin folder is set in your PATH environment variable. This will control which toolchain, 32-bit or 64-bit, is used for building.  
Eg: Add c:\mingw64\bin to PATH.


## 2. Dependencies
Download, unpack and build required dependencies.
Save them in c:\deps folder.

### 2.1 OpenSSL:  https://www.openssl.org/source/openssl-1.0.2s.tar.gz
From a MinGw shell (C:\MinGW\msys\1.0\msys.bat), unpack the source archive with tar (this will avoid symlink issues) 
then configure and make:

NOTE: For 32-bit builds, when you run the ./Configure command below, you must change mingw64 to mingw.

Exact Steps:

    $ cd /c/deps/

    $ tar xvfz openssl-1.0.2s.tar.gz

    $ cd openssl-1.0.2s

    $ ./Configure no-zlib no-shared no-dso no-krb5 no-camellia no-capieng no-cast no-cms no-dtls1 no-gost no-gmp no-heartbeats no-idea no-jpake no-md2 no-mdc2 no-rc5 no-rdrand no-rfc3779 no-rsax no-sctp no-seed no-sha0 no-static_engine no-whirlpool no-rc2 no-rc4 no-ssl2 no-ssl3 mingw64

    $ make depend

    $ make

### 2.2 Berkeley DB: http://download.oracle.com/berkeley-db/db-4.8.30.tar.gz
From a MinGW shell unpack the source archive, configure and make:

    $ cd /c/deps/

    $ tar xvfz db-4.8.30.tar.gz

    $ cd db-4.8.30/build_unix

    $ ../dist/configure --enable-mingw --enable-cxx --disable-shared --disable-replication

    $ make


### 2.3 Boost: https://sourceforge.net/projects/boost/files/boost/1.59.0/
Download either the zip or the 7z archive, unpack boost inside your C:\deps folder, then bootstrap and compile 
from a Windows command prompt:

NOTE: make sure you don't use tarballs, as unix EOL markers can break batch files.

This will compile the required boost libraries and put them into the stage folder (C:\deps\boost_1_59_0\stage).

NOTE: Run these commands with the normal CMD interpreter, not msys!!

    **C:\deps\boost_1_59_0>** cd C:\deps\boost_1_59_0\

    **C:\deps\boost_1_59_0>** ./bootstrap.bat gcc

    **C:\deps\boost_1_59_0>** ./b2 --build-type=complete --with-chrono --with-filesystem --with-program_options --with-system --with-thread toolset=gcc variant=release link=static threading=multi runtime-link=static stage



### 2.4 Libnevent https://sourceforge.net/projects/levent/files/release-2.0.22-stable/libevent-2.0.22-stable.tar.gz/download
Download and unpack, then run from the mysys shell:

    $ tar -xvfz libevent-2.0.22-stable.tar.gz 

    $ mv ./libevent-2.0.22-stable ./libevent-2.0.22

    $ cd libevent-2.0.22

    $ ./configure --disable-shared

    $ make


### 2.5 Miniupnpc https://miniupnp.tuxfamily.org/files/download.php?file=miniupnpc-2.0.20170509.tar.gz