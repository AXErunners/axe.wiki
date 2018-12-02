# SPV protocol
![](https://raw.githubusercontent.com/AXErunners/media/master/etc/axe-electrum-v3233macos-scrnsht.png)
[Electrum client](https://github.com/AXErunners/electrum-axe) (thin client) downloads the blockchain headers from [electrumx](https://github.com/kyuupichan/electrumx) nodes and performs Simple Payment Verification. Electrum clients are not verifying blocks since they don't have a full copy of the blockchain. This protocol allows low resource usage and faster workflow.
 
![](https://raw.githubusercontent.com/AXErunners/media/master/etc/axe-electrum-wzd-seed-v3233macos-scrnsht.png)

Electrum client is an [HD wallet](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) that generates mnemonic seed as a private key. These seeds do not require regular backups, enables simpler administration.