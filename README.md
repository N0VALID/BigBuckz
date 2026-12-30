# Big Buckz

**[Download the Quest playtest](https://github.com/N0VALID/BigBuckz/releases)** · Solo or two players · Meta Quest 2, 3, 3S and Pro

Point at **Tap to Start** on the garage monitor and squeeze the right trigger. Choose **Play**, select a map and difficulty, then choose **Start Job**. The loading screen shows progress. The clock starts when you arrive. Your time, health, payout and discovered code appear at the upper left.

![The garage computer showing Quickstop and a compact pistol on the workbench](garage.png)

| Difficulty | Quickstop | Crown Pawn | Payout |
| --- | ---: | ---: | ---: |
| Relaxed | 120 seconds | 105 seconds | 90% |
| Standard | 90 seconds | 75 seconds | 100% |
| Expert | 70 seconds | 55 seconds | 125% |

## Equipment wheel

Tap **A** to open the wheel. Tilt the right stick toward a slot and release the stick to equip it. You can also hold **A**, point the left stick and release **A**, or point the controller at a slot and squeeze the trigger. **B** cancels. The clock keeps running.

| Direction | Selection |
| --- | --- |
| Up | Empty hands |
| Left | Crowbar in your left hand |
| Right | Your current Gear Shop weapon in your right hand |

Every player starts with a basic crowbar. The shop upgrade shortens each pry. Stow any carried loot before opening the wheel. Passive gear works automatically.

## Quest controls

| Control | Action |
| --- | --- |
| Left stick | Walk |
| Right stick | Snap turn or rotate an item in the garage |
| Left grip | Pry, search, read a note or hold the Quickstop clerk |
| Right grip | Pick up loot, then release over the duffel |
| Right trigger | Select, press a keypad button or fire a drawn weapon |
| A | Open the equipment wheel |
| B | Cancel the wheel, go back or open the leave confirmation |

From the garage home screen, choose **Standby** or press **B** to return to the animated logo. Tap the monitor again whenever you return to the garage, including after a job.

**Keep Playing** or a second press of B closes the confirmation. A solo game pauses while you decide. In co-op the clock keeps running. Choosing **Leave Job** ends the session for both players and forfeits the current payout.

## Quickstop

1. Select **Crowbar** on the wheel. Step behind the checkout and reach toward the register with your left controller. Hold the left grip and follow the **Press Down** and **Lift Up** prompts three times. Releasing early cancels the pry.
2. Reach into the open drawer with your right hand and hold the right grip. The duffel swings up on your left. Release the bundle over the opening. A missed drop stays in your hand. Money counts only when it lands inside.
3. Explore the staff office. Search the desk drawers with the left grip. The four-digit code can be in the till, in either drawer, on the desktop, on the bulletin board, on the filing cabinet or beside the closing checklist. **You can enter a code you saw without touching the yellow note.** Using the left grip on a loose note saves the code for both players.
4. Point at the safe keypad and use the trigger to enter the code. The fourth digit submits it. The arrow erases one digit and C clears the entry. Move the cash into the bag.
5. Once the register cash is stowed, you can leave in the red car. The office is optional.

The clerk has a hold and release interaction. Select **Hands** and hold the left grip when the clerk prompt appears. Officers facing the player holding the clerk stop dealing damage while the player looks toward them. Turning away ends that protection.

## Crown Pawn

Crown Pawn still requires finding the safe note before using the keypad. Two armed clerks watch the cases. They react if they see a drawn weapon or theft. The register stays guarded until both clerks are down. Stowing any one display item unlocks the getaway, so you can finish without the till.

Point at a collectible or exposed cash to see the green price, including bonuses. At Standard difficulty the mixtape pays $8, pocket game $35, headphones $45, film camera $125, gold watch $260 and ruby ring $500. Your teammate sees what you carry and which displays are empty.

## Police response

Only patrol detection or an expired timer calls backup. The initial patroller can be taken out of play before detection. Collecting loot and alerting the pawn clerks do not call police. When **Police Alerted** appears, the siren builds as two cars approach. Officers open the doors, step out and join the pursuit after eight seconds.

## Garage prices

Choose **Gear Shop** to inspect weapons, tools and attachments or **Outfit** to pick a jacket. A new profile starts with **$180** and a compact pistol. On Standard the register pays $170. Each desk drawer holds $25 and the safe adds $160. A full Quickstop run pays $380, or $456 with the large duffel. A failed run pays nothing. The balance, purchases, outfit and equipped gear save on the headset.

| Equipment | Price | Effect |
| --- | ---: | --- |
| Compact pistol | Included | Two hits per officer |
| Pulse SMG | $400 | Rapid fire |
| Comet | $600 | One hit with slower recovery |
| Kestrel | $850 | One hit with faster recovery |
| Police radio | $140 | Adds 20 seconds |
| Crowbar | $180 | Halves the minimum pry time from 2.5 to 1.25 seconds |
| Runners | $280 | Move 12% faster |
| First aid kit | $320 | Adds 50 crew HP |
| Large duffel | $480 | Adds 20% to the payout |
| Beam lamp | $90 | Illuminates the area in front of you |
| Echo sight | $180 | Expands aim assist by 30% |
| Flux cell | $260 | Reduces shot recovery time by 15% |

Choose a weapon, then open **Attachments**. Each attachment is a one-time purchase. Fit or remove it separately on each weapon. You can use all three together.

## Two players

Both players need v0.5.0. Choose **Crew → Create Room** and give the 12-character code to one friend. They choose **Crew → Enter Code**. The host starts the job after both players connect. You share crew health, the timer and loot. Each player keeps their own weapon and attachments. You can see one another’s arm movements, gloves, bundles and bags. Each item can only be picked up once. Both must reach the car and both receive the full payout.

Rooms use the public EMQX test broker. The game encrypts room messages using the invite code. The broker can see connection details and traffic timing. Availability and latency can vary. Solo runs work offline.

## Installing updates

If you have v0.1.0, open the new release and install **BigBuckz.apk** over your existing copy. Keep the app installed to preserve progress.

From v0.2.0 onward, the game checks for new releases at startup. **Update** downloads the APK and verifies its release digest, package name, version and signing certificate. Quest asks for confirmation before installation. If the installer doesn't open, look in **Files → Downloads** for the versioned APK. Choose **Later** to keep playing. The exact installation options depend on the headset's software and permissions.

This is a playtest. Headset performance, controller alignment and the Android installation prompt still need verification on a physical Quest.

Built with [Godot](https://godotengine.org/license/) and [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors). Includes [Poly Haven](https://polyhaven.com/license) CC0 models and materials. Barlow Condensed and IBM Plex Mono use the SIL Open Font License.
