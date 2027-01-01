# Big Buckz player guide

[Back to Big Buckz](../README.md) · [Quest controls](#quest-controls) · [Online co-op](#online-crew) · [Shop prices](#garage-prices) · [Updates](#installing-updates)

**[Quest playtest v0.9.0](https://github.com/N0VALID/BigBuckz/releases/tag/v0.9.0)** · Solo or a crew of up to four · Meta Quest 2, 3, 3S and Pro

Point at **Tap to Start** on the garage monitor and squeeze the right trigger. Choose **Play**, pick a map and difficulty, then select **Start Job**. Each location has an 8.6-second preview with a clue. Press either trigger to skip. In co-op, everyone must vote to skip. The job clock starts after the preview.

![Five locations on the garage briefing screen](../garage.png)

| Difficulty | Quickstop | Crown Pawn | Willow Lane | Glass Court | Mercer Bank | Payout | Gun hits at 100 HP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Relaxed | 120 s | 105 s | 110 s | 100 s | 105 s | 90% | 4 |
| Standard | 90 s | 75 s | 80 s | 70 s | 75 s | 100% | 3 |
| Expert | 70 s | 55 s | 60 s | 50 s | 55 s | 125% | 2 |

Quickstop, Crown Pawn, Willow Lane and Glass Court each have four floor plans. The game picks a different one when you revisit a location. In co-op the host’s choice applies to everyone. Look for the staff entrance and aisle ends in the shops. In the houses, watch for a different route to the study or bedroom. Mercer Bank keeps its own fixed layout.

**Each run draws a fresh set of bonus finds.** Quickstop, Crown Pawn and Willow Lane each have two. Glass Court and Mercer Bank each have four. The host rolls the items and their prices for the whole crew. Look for a card wallet, folding phone, studio recorder, vintage pen set, jade pendant, collector coin, silver lighter or sports earphones. The green price includes your difficulty and gear bonuses.

## Quest controls

| Control | Action |
| --- | --- |
| Left stick | Walk |
| Right stick | Snap turn or rotate the garage display |
| Either grip | Use entry prompts, pry, open drawers, slide the mirror, save a code or take loot |
| Release the same grip | Stow one item over the opening of the opposite hand’s duffel |
| Left grip | Hold or release the Quickstop clerk when prompted |
| Either trigger | Skip the preview or tap a safe key |
| Right trigger | Select a menu item |
| Grip at your hip | Draw a Compact, Comet or Stun Gun with either hand. Grip again at that hip to put it away. |
| Grip over your shoulder | Draw or stow a larger weapon on your back |
| Trigger on the drawing hand | Use the equipped weapon |
| A | Open the [equipment wheel](#equipment-wheel) |
| B | Go back, cancel a purchase, close the wheel or open the leave prompt |
| Hold the Meta button | Recenter the view |

**Watch the rim of the duffel.** The bag follows your free hand. Move the item over the opening until the rim lights green and the controller holding the item gives a short buzz if vibration is on. Release that grip when the prompt says **Release Left Grip** or **Release Right Grip**. If you miss, the item stays in your hand. Only a successful drop adds to the shared take.

At the leave prompt, press **B** again to keep playing. Solo jobs pause at the leave prompt. In co-op the clock keeps running. **Leave Job** closes the session for the crew and forfeits the current payout.

## Equipment wheel

Hold **A**, move either hand a few centimetres toward your choice and release **A**. The gesture starts wherever your hand was when you opened the wheel. A small turn of the wrist works too. To use a stick, tap **A**, tilt either stick and let it spring back to center. You can also point and squeeze the trigger. Stow carried loot first. The clock keeps running.

| Up | Left | Right | Down |
| --- | --- | --- | --- |
| Empty hands | Crowbar | Equipped weapon | Glass cutter, when equipped on a house job |

![The equipment wheel with the hip slot highlighted](media/equipment-wheel.jpg)

## Online crew

Everyone needs v0.9.0 and an internet connection. Choose **Crew → Create Room** and share the 12-character room code privately with up to three friends. They choose **Crew → Enter Code**. Wait for everyone to connect before the host starts a job. You can’t join mid-run.

The host picks the map, difficulty and getaway car. Everyone shares health, time and loot. Each player keeps their own weapon, parts, outfit and intel. You can see teammates carrying items and filling their bags. Each item can be taken once. Everyone must reach the car empty-handed. Each player receives the full payout.

Rooms use the public EMQX test broker. The game encrypts room messages using the invite code. The broker can see connection details and traffic timing. Availability and latency can vary. Solo runs work offline.

## Quickstop

**Stow one register bill.** Choose the crowbar on the wheel, reach toward the register from behind the counter and hold either grip. Follow **Press Down** and **Lift Up** three times. Release after opening the drawer and take one bill at a time.

The clerk usually raises both hands on seeing a drawn weapon. Sometimes the clerk fights back instead. If the clerk prompt appears, select **Hands** and hold the left grip to use it. The two bonus finds add to the payout. You still need a bill from the till.

**Optional office safe.** The code can be in the till, either desk drawer, on the desktop, bulletin board, filing cabinet or closing checklist. Enter the four digits as soon as you see them. Gripping a loose note saves the code for the crew. The fourth digit submits it, the arrow erases one digit and **C** clears the entry.

## Crown Pawn

**Stow one valuable or one register bill.** A bonus find counts. Two clerks react if they see theft or a drawn weapon. Most have pistols, but a clerk with a bat can step out from behind the counter. The till stays guarded while either clerk is active. The office safe uses the same keypad as Quickstop.

Point at an item to see its green price including bonuses. On Standard, the mixtape pays $8, pocket game $35, headphones $45, film camera $125, gold watch $260 and ruby ring $500.

## Willow Lane

**Stow two different valuables.** Choose from six regular items and two bonus finds. For the five-star objective, collect the first press tape, film camera, headphones, gold watch, pocket game and ruby ring. The desk holds extra cash. There’s no register or safe.

## Glass Court

**Stow three different valuables.** The six regular items around the courtyard range from $120 sunglasses to a $680 watch on Standard. Two new wings add a record collection, a dining nook, a billiard table and four bonus finds. Any combination of three valuables counts.

Five cameras cover the house. With **Camera Hack**, the red sweep on the floor shows where each camera can see. It moves with the lens and stops at walls. Only the player with the upgrade sees it. Watch the camera detection meter. It fills in about **1.35 seconds** of continuous exposure and falls when you leave view. A full meter wakes sleeping residents and can start one call. A camera in an empty house gets no answer.

![A camera sweep stops at the courtyard wall](media/camera-sweep.webp)

**Optional bedroom safe.** Look for the four-digit code on the study desk or in either drawer. Hold either grip at the main bedroom mirror to slide it aside. Enter the code on the black safe. You can use the digits without picking up the note. The safe holds five to nine $90 bundles on Standard.

## House jobs

Both homes have **zero to three residents**. Any can start asleep. Neither house has an outdoor patrol. A resident who sees the crew can start a **10-second call**. Witnesses have separate timers. A completed call brings police. Some residents fight back instead. They may already have a knife or run to a cabinet for a pistol.

To stun a resident, equip the **Stun Gun** under **Gear Shop → Weapons**, draw it from a hip or the wheel and use the trigger on the drawing hand. A grip alone won’t stun anyone. Other weapons can kill residents. A stunned or downed resident stops calling.

| Entry prompt | What to do |
| --- | --- |
| Door check | Hold either grip. The front and back doors roll separately each visit. Openings are shared by the crew. |
| Lockpick | Follow four horizontal motion cues. A pick has a 24% chance to break halfway through. Buy a replacement in the garage. |
| Glass cutter | Equip it in **Gear Shop → Entry** before the job. Open the wheel with **A** and choose **Cutter** at the bottom. Hold either grip and trace the ring in either direction. The cutter is reusable. |
| Garden stone | Grip a stone by the path, release, then hold a grip again at a window. Broken glass wakes sleepers. |

## Mercer Bank

**Stow two items from inside the vault.** The two teller envelopes and four bonus finds in Operations and Advisory add to your payout. Only the four items behind the vault door count toward the getaway.

**Watch the alerts.** One guard patrols outside and another walks the lobby. Five cameras cover the branch. A drawn weapon, handling loot or entering the restricted area can raise suspicion. Once the third vault light comes on, cameras flag anyone they see. A full camera or guard meter alerts police directly.

**Each teller has a separate alarm button.** When a teller recovers, a countdown shows how long until they press it. Nearby shots can reset the fear timer for tellers in view. Stun shots don’t reset it. On Expert, tellers recover faster. Once the alarm sounds, some staff may fight back.

- The job screen checks for a **ski mask** ($35 per player) and **dynamite** ($9,500 once for the crew). Anyone can supply the shared unlock. The bank fits the mask automatically and both purchases last across runs.
- Choose **Hands** on the wheel and reach toward the pulsing amber outline on the vault door. Hold either grip until one light comes on, release and repeat for all three lights. A teammate can take over between lights.
- The third light caps the remaining clock at **44 / 34 / 26 seconds** on Relaxed / Standard / Expert. A police radio adds 20 seconds to this limit. The door takes about three seconds to roll clear.
- The cash bundle pays $640, the bond folio $830, the pocket watch $1,100 and the gold $1,450 on Standard. The two teller envelopes pay $110 and $190. These six items total **$4,320** before gear bonuses, plus whatever you find in the side rooms.

## Police response

Defeated enemies have a brief blood effect. Stun hits have none. Turn it off for your headset in **Settings → Blood Effects**.

Quickstop, Crown Pawn and Mercer Bank have outdoor patrols. A patrol sighting, an expired timer, a completed call or a bank alarm brings police. The amount in your duffel never triggers an alert. When **Police Alerted** appears, a siren builds as two cars approach. Officers join the pursuit after eight seconds.

If the crew hasn’t fought back, a nearby officer can start a 2.6-second arrest countdown. The meter falls as you move away. **BUSTED** and **YOU DIED** each lead to a report. Failed runs pay nothing.

## The getaway

Once you meet the objective, follow the marker to the car. Stow every carried item and gather the crew. The getaway scene shows the crew boarding and the car turning onto the road.

**Five stars** require an escape, no alarm, the cash target, Expert difficulty and the map’s bonus objective. Each earns one star on a successful run. Your best rating appears on the briefing card.

| Map | Cash target | Bonus objective |
| --- | ---: | --- |
| Quickstop | $350 | Stow every bill from the office safe |
| Crown Pawn | $650 | Stow every bill from the office safe |
| Willow Lane | $850 | Stow all six regular valuables |
| Glass Court | $1,350 | Stow every bill from the bedroom safe |
| Mercer Bank | $3,350 | Stow all four vault items |

## Garage prices

![Two-column gear list and the inspection turntable](media/gear-shop.png)

A new profile starts with **$180**, a compact pistol and a **free basic crowbar**. The optional $180 **Crowbar Upgrade** halves the crew’s pry time when equipped.

On the larger monitor, open **Gear Shop** and choose a category on the left. Tap an item’s tile for details. **Inspect** rotates the display. **Buy** shows the item, price and remaining balance. Choose **Confirm** to pay or **Cancel** to go back. Progress saves on the headset.

Equip a weapon before opening **Parts**. Each part belongs to that weapon. You can remove it and refit it for free. Switching weapons restores each weapon’s saved parts. Buying the same part for another weapon costs the full price.

| Weapons | Price | Tools | Price |
| --- | ---: | --- | ---: |
| Compact pistol | Included | Crowbar upgrade | $180 |
| Stun gun | $950 | Police radio, +20 s | $640 |
| Pulse SMG | $1,450 | Grip pads, 30% shorter pickups | $670 |
| Comet | $2,300 | Runners, 12% faster | $780 |
| Kestrel | $3,200 | First aid kit, +50 crew HP | $1,100 |
| Viper rifle | $4,800 | Lined vest, +25 crew HP | $1,650 |
| M4 carbine | $6,400 | Large duffel, +20% payout | $2,600 |
| Light machine gun | $9,800 | Lockpick | $75 |
| Minigun, five stars at Glass Court required | $45,000 | Glass cutter | $340 |

| Part | Price | Effect |
| --- | ---: | --- |
| Beam lamp | $90 | Lights the area ahead |
| Echo sight | $580 | Expands aim assist by 30% |
| Flux cell | $850 | Reduces shot recovery time by 15% |
| Stabilizer | $900 | Halves visible kick |
| Impact core | $1,800 | Adds one impact point, unavailable on the stun gun |

**Intel** upgrades build on each other. Buy them in order. Camera Hack is a separate purchase.

| Intel | Price | Benefit |
| --- | ---: | --- |
| Camera Hack | $5,300 | Camera coverage at Glass Court and Mercer Bank |
| I | $1,800 | Total available take in the preview |
| II | $6,400 | Character markers through walls within 3.25 m |
| III | $14,500 | 6.5 m range |
| IV | $32,000 | 11 m range |
| V | $100,000 | Map-wide range |

**Cars** include the Corsa V12 ($17,500), Atlas 4x4 ($24,600) and Sterling GT ($38,000). Unequip a car to use the default vehicle.

**Outfit** offers six jackets, four lens colors and four glove finishes. Choose **Accessories** for glasses ($560) or a ski mask ($35). Find dynamite ($9,500) in **Entry** for [Mercer Bank](#mercer-bank). The grapple rope ($3,900) is reserved for a future job.

Use **Settings** to adjust menu music, sound effects, blood effects, snap turn angle and vibration. Music continues across menu pages and fades at the start of the job.

## Installing updates

If you have v0.1.0, open the new release and install **BigBuckz.apk** over your existing copy. Keep the app installed to preserve progress.

From v0.2.0 onward, the game checks for new releases at startup. **Update** downloads the APK and verifies its release digest, package name, version and signing certificate. Quest asks for confirmation before installation. If the installer doesn't open, look in **Files → Downloads** for the versioned APK. Choose **Later** to keep playing. The exact installation options depend on the headset's software and permissions.

This is a playtest. Headset performance, controller alignment and the Android installation prompt still need verification on a physical Quest.

## Credits

Built with [Godot](https://godotengine.org/license/) and [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors). Includes [Poly Haven](https://polyhaven.com/license) CC0 models and materials. Barlow Condensed and IBM Plex Mono use the SIL Open Font License.
