# Big Buckz

**[Get the Quest playtest](https://github.com/N0VALID/BigBuckz/releases)**

Start at the garage workbench. Point your right controller at the terminal and squeeze the trigger. Open **Gear Shop**, select an item and turn it with the right stick. **Inspect** plays the item's animation. Your first $250 can buy a crowbar or a police radio. One successful run pays enough to try more gear.

![The Big Buckz workbench](garage.png)

The first build focuses on the animated opening and the shop. Quickstop is the only playable job and still uses prototype scenery and characters. The APK targets Meta Quest 2, 3, 3S and Pro with Touch controllers. Physical headset testing is pending.

| Gear | Price | Effect |
| --- | ---: | --- |
| Spark pistol | Included | Unlimited charge |
| Crowbar | $200 | Opens the gold bonus case for another $280 |
| Pulse SMG | $475 | Faster fire and double damage |
| Police radio | $225 | Adds 20 seconds to the clock |
| First aid kit | $350 | Adds 50 crew HP |

Purchases and equipped gear save on the headset. Switch weapons or turn off a utility in the shop without paying again.

## Quickstop

Walk with the left stick. Use the right stick for snap turns. Squeeze the left grip near a marked case to collect it. The police arrive after 90 seconds or as soon as you have two cases. Fire with the right trigger. Look at your left wrist to see time, health and loot. Head back to the red car to bank your cash. B abandons the current run.

## Two players

Choose **Crew → Create Room**. Give the 12-character code to one friend. They choose **Crew → Enter Code** and the host starts the job after both players connect. Both players must reach the car. Both keep the payout.

Online rooms use the public EMQX test broker. The game encrypts room messages using the invite code. The broker can see connection details and traffic timing. Room availability and latency can vary. Solo runs work offline.

## Updates

The game checks this repository's public releases at startup. If a newer version includes a Quest APK, you can open its release page or choose **Later**. Installation is manual.

Built with [Godot](https://godotengine.org/license/) and [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors). The garage uses [Poly Haven](https://polyhaven.com/license) CC0 props, textures and lighting. Barlow Condensed and IBM Plex Mono are available under the SIL Open Font License.
