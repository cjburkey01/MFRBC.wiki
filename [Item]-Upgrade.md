There is currently only one type of upgrade.

* Upgrades
  * Speed Upgrade
    * For every 3 upgrades added to a quarry, it mines two more blocks per mining operation.
    * ```this.blocksPerRun = 1 + (int) Math.floor((float) getUpgradeCount(_Items.itemUpgradeSpeed) / 1.5f);```