# General Upgrade Notes for the Marscoind node from v.1.5 to v.1.6

If you already have a running node in most cases the upgrade is very easy.

First, go to your ./marscoin installation folder and do

`git pull`

`git checkout master-1.6`

followed by 

`./autogen.sh`

`./configure`

`make`

If you are on an older OpenSSL library, you may have to upgrade your OpenSSL library with

`sudo apt-get install libssl-dev`