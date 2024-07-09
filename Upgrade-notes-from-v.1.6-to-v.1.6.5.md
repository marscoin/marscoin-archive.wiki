## Upgrade Notes from v.1.6 to v.1.6.5 and v.1.7 to v.1.7.5

This upgrade introduces the **ASERT (Aserti3-2d)** Difficulty Adjustment Algorithm to Marscoin at block 3,000,000. ASERT is a significant improvement over traditional difficulty adjustment algorithms, providing more regular block times under varying network conditions. This algorithm was initially proposed and implemented by Bitcoin Cash and has proven effective in maintaining consistent block intervals even with dramatic changes in hash rate.

For more detailed information on the ASERT algorithm, you can visit [Bitcoin Cash's reference documentation](https://reference.cash/protocol/blockchain/proof-of-work/difficulty-adjustment-algorithm).

### Upgrade Process for Existing Installations
For users already running Marscoin 1.6, upgrading to version 1.6.5 involves a few simple steps:
1. Checkout the latest 1.6.5 release:
   ```bash
   git checkout master-1.6.5

2. Pull the latest updates:
   ```bash
   git pull

3. Compile the new version:
   ```bash
    make

This process ensures that your node is updated with the latest enhancements in stability and performance brought by the ASERT algorithm. Similar steps apply for upgrading from 1.7 to 1.7.5, ensuring all users benefit from improved network performance.