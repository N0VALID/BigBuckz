# Big Buckz

**[Download the Quest playtest](https://github.com/N0VALID/BigBuckz/releases)** · Solo or two players · Meta Quest 2, 3, 3S and Pro

The garage is your starting point. Point the right controller at the terminal and squeeze the trigger. Select **Gear Shop** to browse weapons, tools and attachments, or **Outfit** to pick a jacket. Use the right stick to rotate the model and **Inspect** to see it in motion.

![The Big Buckz garage with its animated title and inspection stand](garage.png)

## Quickstop

1. **Open the register.** Step behind the checkout counter and face the till. Reach toward it with your left controller and hold the left grip until the drawer opens. Releasing early cancels the pry. The basic bar is included.
2. **Stow the cash.** Reach into the open drawer and hold the right grip. Your weapon is put away and a duffel swings up into your left hand. Move the bundle over the opening and release the right grip. If you miss, the bundle stays in your hand. The payout changes only when the money goes inside.
3. **Explore the staff office.** Use the left grip to search each desk drawer. A new four-digit code appears on a note in the till, in either drawer or on the desktop. Read a desktop note with the left grip. Both players can see a discovered code on their wrists.
4. **Try the safe.** Aim the right controller at the physical keypad and press the trigger for each digit. The fourth digit submits the code. Use the arrow to erase a digit or C to clear. Once the door opens, move the cash into your bag.
5. **Return to the red car.** Stowing the register cash unlocks the getaway. The office is optional. Both crew members must reach the car together.

**Loot never triggers an alarm.** A patrol crosses the forecourt. If an officer spots either player or the 90-second timer expires, the crew sees **Police Alerted**. The approaching siren gets louder over eight seconds before backup arrives.

| Quest control | Action |
| --- | --- |
| Left stick | Walk |
| Right stick | Snap turn or rotate an item in the garage |
| Left grip | Hold to pry, search or read |
| Right grip | Take cash and release it over the duffel |
| Right trigger | Select, press a keypad button or fire |
| Left wrist | Check time, health, cash and a discovered code |
| B | Go back or abandon a job |

## Garage prices

A new profile starts with **$180** and a compact pistol. The register pays $170. Each desk drawer holds $25 and the safe adds $160. A full run pays $380, or $456 with the large duffel. A failed run pays nothing. The balance, purchases, outfit and equipped gear save on the headset.

| Equipment | Price | Effect |
| --- | ---: | --- |
| Compact pistol | Included | Two hits per officer |
| Pulse SMG | $400 | Rapid fire |
| Comet | $600 | One hit with slower recovery |
| Kestrel | $850 | One hit with faster recovery |
| Police radio | $140 | Adds 20 seconds |
| Crowbar | $180 | Halves the register hold from 2.5 to 1.25 seconds |
| Runners | $280 | Move 12% faster |
| First aid kit | $320 | Adds 50 crew HP |
| Large duffel | $480 | Adds 20% to the payout |
| Beam lamp | $90 | Illuminates the area in front of you |
| Echo sight | $180 | Expands aim assist by 30% |
| Flux cell | $260 | Reduces shot recovery time by 15% |

Choose a weapon, then open **Attachments**. Each attachment is a one-time purchase. Fit or remove it separately on each weapon. You can use all three together.

## Two players

Both players need v0.3.0. Choose **Crew → Create Room** and give the 12-character code to one friend. They choose **Crew → Enter Code**. The host starts the job after both players connect. You share crew health, the timer and loot. Each player keeps their own weapon and attachments. You can see one another’s arm movements, gloves, bundles and bags. A cash bundle can only be picked up once. Both must reach the car and both receive the full payout.

Rooms use the public EMQX test broker. The game encrypts room messages using the invite code. The broker can see connection details and traffic timing. Availability and latency can vary. Solo runs work offline.

## Installing updates

If you have v0.1.0, open the new release and install **BigBuckz.apk** over your existing copy. Keep the app installed to preserve progress.

From v0.2.0 onward, the game checks for new releases at startup. **Update** downloads the APK and verifies its release digest, package name, version and signing certificate. Quest asks for confirmation before installation. If the installer doesn't open, look in **Files → Downloads** for the versioned APK. Choose **Later** to keep playing. The exact installation options depend on the headset's software and permissions.

This is a playtest. Headset performance, controller alignment and the Android installation prompt still need verification on a physical Quest.

Built with [Godot](https://godotengine.org/license/) and [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors). Includes [Poly Haven](https://polyhaven.com/license) CC0 models and materials. Barlow Condensed and IBM Plex Mono use the SIL Open Font License.
