The '''testnet''' is an alternative Marscoin [[block chain]], to be used for testing. Testnet coins are separate and distinct from actual marscoins, and are never supposed to have any value. This allows application developers or Marscoin Devs to experiment, without having to use real coins or worrying about breaking the main Marscoin chain.

Run marscoin-qt or marscoind with the -testnet flag to use the testnet (or put testnet=1 in the marscoin.conf file).


==Differences==
* Default Marscoin network protocol listen port is 18337 (instead of 8338)
* Default RPC connection port is 19981 (instead of 9981)
* The protocol message header bytes are 0xfcc1b7dc (instead of 0xfbc0b6db) 
* The IsStandard() check is disabled so that non-standard transactions can be experimented with.


===Block explorers===
* [https://testnet.marscoin.org Marscoin Testnet explorer]

[[Category:Technical]]
[[Category:Developer]]

{{Marscoin documentation}}
