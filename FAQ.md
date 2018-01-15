**Q**: I started the transaction, but my laptop crashed and now coins amount is wrong after the reboot.<br />

**A**: Open the wallet and pull the console from debug window. Use the command `repairwallet` and restart the program.
- - -
**Q**: Is it possible to prevent a certain amount of coins from staking?

**A**: Yes. Set Reserve option in Properties for Qt wallets. For terminal clients - command `reservebalance true 15` will keep 15 AXE coins spendable and out of staking. To unlock coins enter `reservebalance false`.
- - - 
**Q**: The wallet cannot connect to the main network.

**A**: You might need to add extra nodes into `axe.conf` from block explorer's network tab.