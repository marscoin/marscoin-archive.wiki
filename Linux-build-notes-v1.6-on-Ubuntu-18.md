# To Build
---------------------

```bash
./autogen.sh
./configure
make
make install # optional
```

Dependency Build Instructions: Ubuntu & Debian
----------------------------------------------
Build requirements:

	sudo apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev
	sudo apt-get install libboost-all-dev

 db4.8 packages are available [here](https://launchpad.net/~bitcoin/+archive/bitcoin).
 You can add the repository using the following command:

        sudo add-apt-repository ppa:bitcoin/bitcoin
        sudo apt-get update


# Troubleshooting

    configure: error: No working boost sleep implementation found.


It might be that your system has boost in a different place. Try:

`./configure --with-boost=/usr/lib/x86_64-linux-gnu`