Technical Toolbox will additionally serve as a method of preserving legacy or bugged mechanics as versions change and these are changed or fixed. All will defer to vanilla behavior by default, but can be enabled via the configuration command. For more information on how to use the configuration command or set the configurations, see the [configuration page](https://github.com/birblett/technical-toolbox/wiki/Configuration#command).

***

## List of configurable mechanics

* Trapdoor-based update skipping (`mechanicUpdateSkipping`) - Allows for trapdoors to be used to update skip. For 1.20+ only.
* Disable portal POI property check (`mechanicDisablePoiPropertyCheck`) - In 1.16 versions, a small change was made to nether portal POIs such that they would always check for a portal block at the destination location. This reverts that change, making portal-less POIs possible again.