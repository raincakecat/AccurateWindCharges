# AccurateWindCharges

AccurateWindCharges removes the random launch spread from player-thrown wind charges. Their launch direction follows the player's aim, while preserving the projectile's launch speed. Player-thrown wind charges use the full 0.3-block entity collision margin immediately, including at close range.

## Installation

Download the JAR from [Releases](https://github.com/raincakecat/AccurateWindCharges/releases), put it in your server's `plugins` folder, and restart the server. One JAR supports Paper 1.21.11, 26.1.1, 26.1.2, 26.2, 26.3, 26.4, and 26.4.1. Remove any older AccurateWindCharges JAR before installing an update.

Paper 1.21.11, 26.2, and 26.3 were tested with six actual player-initiated wind charge throws on each server, across horizontal and steep upward and downward angles. A server-side observer verified that each launch velocity matched the player's aim. The 26.2 and 26.3 tests used an older test client through ViaVersion and ViaBackwards. A close-range target just outside its normal hitbox was hit on all three versions; a 26.3 control with the previous plugin missed. On 26.3, a target outside the 0.3-block margin was also missed. A close-range player throw also hit its target on 26.1.1, 26.1.2, 26.4, and 26.4.1 using ViaVersion and ViaBackwards for the test client. The tested 26.1.1 and 26.4 Paper builds were alpha, and the 26.4.1 build was beta. Other gameplay plugin interoperability was not tested.

The plugin sets player-thrown wind charges to an initial server entity age of at least eight ticks to apply Paper's full collision margin immediately. Plugins or server rules that inspect projectile age may observe that age.

## Build

With JDK 21 or newer and Maven installed, run `mvn package`. The resulting JAR is in `target/`.

## License

The plugin is source-available under the use-only terms in [LICENSE](LICENSE). The icon includes a Minecraft texture belonging to Mojang Studios and is subject to its own applicable terms. This project is not an official Minecraft product and is not affiliated with Mojang Studios.

