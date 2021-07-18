The [[Marscoin]] '''data directory''' contains the files necessary for the Litecoin client to run. Each operating system has its own standards for where such directories should be stored, as seen in the table below. For the user, the most important files in the data directory are the '''[[wallet.dat]]''' and '''[[litecoin.conf]]''' files. The [[blockchain]] is also stored in the data directory.

== Location of data directory ==
{| class="wikitable"
! style="min-width:130px;" | Operating system
! style="min-width:266px;" | Default data directory location
! style="min-width:500px;" | Typical path to configuration file
|-
| Linux || $HOME/.marscoin/ || /home/<username>/.marscoin/marscoin.conf
|-
| Mac || $HOME/Library/Application Support/Marscoin/ || /Users/<username>/Library/Application Support/Marscoin/marscoin.conf
|-
| Windows ||%APPDATA%\Marscoin\ || XP -- C:\Documents and Settings\<username>\Application Data\Marscoin\marscoin.conf
Vista, 7 -- C:\Users\<username>\AppData\Roaming\Marscoin\marscoin.conf
|-
|}

== Portable Marscoin - choosing a data directory ==
Changing the data directory from the default location is extremely simple. Launching your marscoin client (marscoind or marscoin-qt) with the flag '''-datadir=<newfolder>''' is the simplest method of running Marscoin from any directory you choose. This method is extremely useful for running the client on a USB key, for example.

In Windows, you can make a shortcut to the Marscoin executable file and enter the properties page (right click, Properties). You can easily append the <code>-datadir</code> flag to the run path: <code> "C:\Program Files (x86)\Marscoin\marscoin-qt.exe" -datadir=F:\Marscoin</code>

: ''Note: You can not run Marscoin from the root directory (eg: <code>F:\</code>), it must be run from its own subdirectory (<code>F:\Marscoin</code>).''

If you've already run the Marscoin client, you just need to move the files from the default data directory to your new directory.

