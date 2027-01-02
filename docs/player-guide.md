# Big Buckz player guide

[Back to Big Buckz](../README.md) · [Quest controls](#quest-controls) · [Online rooms](#online-crew) · [Harbor City](#harbor-city) · [Timed heists](#timed-heists) · [Garage prices](#garage-prices) · [Updates](#installing-updates)

**[Quest playtest v0.10.0](https://github.com/N0VALID/BigBuckz/releases/tag/v0.10.0)** · 1–4 players · Meta Quest 2, 3, 3S and Pro

Point at **Tap to Start** on the garage monitor and squeeze the right trigger.

- **Sandbox → Play Solo** puts you on Central Avenue with a sedan. Explore Harbor City at your own pace.
- **Play → Quickstop → Relaxed → Start Job** gives you two minutes to learn the ropes on your first timed heist.
- To play with friends, [open a room](#online-crew) from **Sandbox** for the city or **Crew** for heists.

## Quest controls

Walk with the **left stick**, snap turn with the **right stick** and hold the **Meta button** to recenter. Point and squeeze the **right trigger** to select a menu item. Use the right stick to rotate the garage display.

| Control | Harbor City | Timed heists |
| --- | --- | --- |
| A | Enter your car or get out after stopping | Stow your tool or weapon |
| B | City menu or back | Leave prompt or back |
| X | Draw or stow a weapon on foot | — |
| Y | Open or close the city map | — |
| Grip near a holster | Draw or stow a weapon | Draw or stow a weapon |
| Grip at the front of your belt | — | Draw or stow a tool |
| Trigger on the weapon hand | Fire on foot | Fire |
| Free hand | Hold trigger or grip to talk, open a till or take loot | Hold grip to use a tool, open a drawer, save a code or take loot |
| Either trigger | Accelerate with the right, brake or reverse with the left while driving | Skip the preview or tap a safe key |

### Belt and holsters

Reach with your grip released. Squeeze once when the prompt appears, then let go. To put an item back, squeeze again at the same spot with the same hand. Finish bagging loot before switching gear.

- **Either hip** holds your Compact, Comet or Stun Gun. For other weapons, reach over either shoulder. Move your hand clear of the holster before firing.
- **The front belt** replaces the equipment wheel on heists. Grab the crowbar on the left, the lockpick in the center or the glass cutter on the right. Either hand works. The pick and cutter appear on house jobs when equipped in **Gear Shop → Entry**.

### Bagging loot

Take one item at a time. If your weapon is holstered, the duffel follows your other hand. **With a weapon drawn**, pick up loot with your free hand. The strap holds the duffel in front of you so you can keep aiming.

Move the item into the opening. When the rim glows green and the release prompt appears, let go with the hand carrying the item. If you miss, bring it back over the rim and try again. On heists the value joins the crew’s take. In the city, [escape the police](#securing-shop-loot) to keep it.

## Online crew

Use **v0.10.0** and an internet connection on every headset. Both modes support four players including the host. Solo play works offline.

| Session | Host | Other players |
| --- | --- | --- |
| Public city | **Sandbox → Public Server** automatically joins an open city or hosts one on your headset | Choose the same option to find an available city |
| Private city | **Sandbox → Create With Code**. Use 6–12 letters or digits. Tap **Random** for a suggestion. Select **Create** | **Sandbox → Join By Code**. Enter the same code and select **Join City** |
| Timed heist | **Crew → Create Room** generates a 12-character invite | **Crew → Enter Code → Join Room** before the job starts |

**In Harbor City**, players can join during a visit. Look for blue dots on the map. Everyone shares the store shelves, but each player has their own car, jobs, police chase and wallet. If the host leaves, another headset can take over.

**On heists**, the host picks the job, difficulty and getaway car. Everyone shares health, time and loot. Each player keeps their own weapon, attachments, outfit and intel. Everyone must stow their loot and meet at the car. Each player receives the full payout on a successful escape.

Use **Crew → Leave Room** to switch from heists to Sandbox. To return from the city, press **B → Leave City → Leave**. Menus pause solo play. Online sessions keep running.

Online rooms use the public EMQX test relay. The game encrypts private room messages using the invite code. Keep the code private and use a fresh one for each visit. Only public cities appear in matchmaking. The relay can see connection details and traffic timing. Availability and latency vary.

## Harbor City

Your first visit starts with **$0**, a street sedan and no weapon. City cash, cars and equipment save separately from your heist profile. Purchases and secured earnings carry over between solo, public and private visits on the same headset.

### Finding your way

Press **Y** to pin a destination. The map covers Junction, Uptown, Docklands and Southbank. Numbers mark **16 stores** and amber letters mark **six contacts**. Select **Resume** and follow the direction and distance to the blue marker. An active job takes priority over your pin.

Press **A** beside your car to get in. Steer with the left stick or squeeze a grip on the steering wheel and turn it. Use the right trigger to accelerate. Squeeze the left trigger to brake and keep holding it to reverse. Stop and press **A** to get out.

Lost the car? Choose **Y → My Car** to find it. Or stand outside with no item in hand and no police pursuit, then choose **B → Deliver Car**.

### City jobs and prices

For a first payday, pin **Finn**. Approach on foot, squeeze a trigger and select **Start Job**. You can drive to Juno Supply, then step out and walk into the marker. That earns enough for a Compact at Kit’s workshop or Runners at Juno Supply.

| Contact | Job | What counts | Time | Pay |
| --- | --- | --- | ---: | ---: |
| Finn | Express Delivery | Reach Juno Supply on foot | 116 s | $525 |
| Rio | Around the Bay | Drive through six checkpoints in order | 124 s | $890 |
| Mara | City Lights | Visit Night Shift, Mercer and North Gallery in order. Step out at each marker | 280 s | $650 |

You can take one job at a time. The reward goes straight to **City** when you finish. Wait 42 seconds to repeat the same job. Use **B → Cancel Job** to quit early.

| Contact | Items for sale in Harbor City |
| --- | --- |
| Kit · Equipment | Compact $340, Pulse $1,180, Comet $1,940, Kestrel $3,220 |
| Vale · Motor Works | Street sedan included, Atlas 4x4 $3,600, Corsa V12 $5,100, Sterling GT $7,450 |
| Juno · Outfitter | Runners $425, Grip Pads $720, Large Duffel $1,300, Road Kit $2,150 |

Select an item to see the price and remaining balance, then **Confirm Purchase**. You can switch between owned cars or weapons for free at their vendors. Juno’s upgrades stay active. Runners boost walking speed by 20%, Grip Pads speed up pickups, the Large Duffel adds 20% to shop loot you escape with and the Road Kit improves acceleration and recovery after a bump.

### Securing shop loot

1. Step inside a numbered store. Hold a trigger or grip near a display to take an item. At a register, hold to open the till, release, then hold again to take cash. You can take three cash bundles and three display items from a fully stocked store.
2. [Stow each item](#bagging-loot) and leave the block. Opening the till or taking merchandise alerts police. A nearby patrol can spot you before the countdown ends. Firing raises the alert immediately.
3. Get more than **35 meters** from where the alert started. Stay outside stores, keep your hands clear of loose loot and stay out of police sight for **13 seconds**. You can escape on foot or by car. Watch **Out of Sight** count down.
4. Wait for **Secured**. The money moves from **Bag** to **City**. Getting busted, disconnecting or leaving with a hot bag costs you that loot. You keep secured cash and purchases.

After an arrest you return to Central Avenue. Stores restock once 145 seconds have passed since the last pickup and everyone has left the store and put away its loot.

## Timed heists

Choose **Play**, pick a map and difficulty, then select **Start Job**. Each location has an 8.6-second preview with a clue. Press either trigger to skip. In co-op, everyone must vote to skip. The clock starts after the preview.

Press **B** to open the leave prompt and **B** again to keep playing. **Leave Job** closes the session for the crew and forfeits the current payout.

| Difficulty | Quickstop | Crown Pawn | Willow Lane | Glass Court | Mercer Bank | Payout | Gun hits at 100 HP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Relaxed | 120 s | 105 s | 110 s | 100 s | 105 s | 90% | 4 |
| Standard | 90 s | 75 s | 80 s | 70 s | 75 s | 100% | 3 |
| Expert | 70 s | 55 s | 60 s | 50 s | 55 s | 125% | 2 |

Quickstop, Crown Pawn, Willow Lane and Glass Court each have four floor plans. The game picks a different one when you revisit a location. The crew shares the host’s layout. Look for the staff entrance and aisle ends in the shops. In the houses, watch for a different route to the study or bedroom. Mercer Bank keeps its own fixed layout.

**Bonus finds change each run.** Look for two at Quickstop, Crown Pawn and Willow Lane or four at Glass Court and Mercer Bank. Watch for a collector coin, jade pendant or vintage pen set. Green prices include difficulty and gear bonuses.

## Quickstop

**Stow one register bill.** Grip the left front belt loop for your crowbar. Release, reach toward the register from behind the counter and hold either grip. Follow **Press Down** and **Lift Up** three times. Release after opening the drawer and take one bill at a time.

The clerk usually raises both hands on seeing a drawn weapon. Sometimes the clerk fights back instead. At the clerk prompt, stow any gear with **A**, then hold the left grip. Release to let go. The two bonus finds add to the payout. You still need a bill from the till.

**Optional office safe.** The code can be in the till, either desk drawer, on the desktop, bulletin board, filing cabinet or closing checklist. Enter the four digits as soon as you see them. Gripping a loose note saves the code for the crew. The fourth digit submits it, the arrow erases one digit and **C** clears the entry.

## Crown Pawn

**Stow one valuable or one register bill.** A bonus find counts. Two clerks react if they see theft or a drawn weapon. Most have pistols, but a clerk with a bat can step out from behind the counter. The till stays guarded while either clerk is active. The office safe uses the same keypad as Quickstop.

Point at an item to see its green price including bonuses. On Standard, the mixtape pays $8, pocket game $35, headphones $45, film camera $125, gold watch $260 and ruby ring $500.

## Willow Lane

**Stow two different valuables.** Choose from six regular items and two bonus finds. For the five-star objective, collect the first press tape, film camera, headphones, gold watch, pocket game and ruby ring. The desk holds extra cash. There’s no register or safe.

## Glass Court

**Stow three different valuables.** The six regular items around the courtyard range from $120 sunglasses to a $680 watch on Standard. The side wings add a record collection, a dining nook, a billiard table and four bonus finds. Any combination of three valuables counts.

Five cameras cover the house. With **Camera Hack**, the red sweep on the floor shows where each camera can see. It moves with the lens and stops at walls. Only the player with the upgrade sees it. Watch the camera detection meter. It fills in about **1.35 seconds** of continuous exposure and falls when you leave view. A full meter wakes sleeping residents and can start one call. A camera in an empty house gets no answer.

![A camera sweep stops at the courtyard wall](media/camera-sweep.webp)

**Optional bedroom safe.** Look for the four-digit code on the study desk or in either drawer. Hold either grip at the main bedroom mirror to slide it aside. Enter the code on the black safe. You can use the digits without picking up the note. The safe holds five to nine $90 bundles on Standard.

## House jobs

Both homes have **zero to three residents**. Any can start asleep. Neither house has an outdoor patrol. A resident who sees the crew can start a **10-second call**. Witnesses have separate timers. A completed call brings police. Some residents fight back instead. They may already have a knife or run to a cabinet for a pistol.

To stun a resident, equip the **Stun Gun** under **Gear Shop → Weapons**, draw it from either hip and use the trigger on the drawing hand. A grip alone won’t stun anyone. Other weapons can kill residents. A stunned or downed resident stops calling.

| Entry prompt | What to do |
| --- | --- |
| Door check | Hold either grip. The front and back doors roll separately each visit. Openings are shared by the crew. |
| Lockpick | Grip the center belt loop or hold a grip at a locked door with a pick equipped. Follow four horizontal motion cues. A pick has a 24% chance to break halfway through. Buy a replacement in the garage. |
| Glass cutter | Equip it in **Gear Shop → Entry** before the job. Grip the right front belt loop and release. At the window, hold a grip and trace the ring in either direction. The cutter is reusable. |
| Garden stone | Grip a stone by the path, release, then hold a grip again at a window. Broken glass wakes sleepers. |

## Mercer Bank

**Stow two items from inside the vault.** The two teller envelopes and four bonus finds in Operations and Advisory add to your payout. Only the four items behind the vault door count toward the getaway.

**Watch the alerts.** One guard patrols outside and another walks the lobby. Five cameras cover the branch. A drawn weapon, handling loot or entering the restricted area can raise suspicion. Once the charge is set, cameras flag anyone they see. A full camera or guard meter alerts police directly.

**Each teller has a separate alarm button.** When a teller recovers, a countdown shows how long until they press it. Nearby shots can reset the fear timer for tellers in view. Stun shots don’t reset it. On Expert, tellers recover faster. Once the alarm sounds, some staff may fight back.

### Mercer requirements

![Mercer Bank briefing with the mask, intel, armor and dynamite counts](../garage.png)

| Who needs it | Gear Shop tab | Item | Cost |
| --- | --- | --- | ---: |
| Every player | Apparel | Ski Mask | $35 |
| Every player | Intel | Intel I or higher | From $1,800 |
| Every player | Armor | Reinforced Armor or Heavy Armor | $4,200 or $7,800 |
| One player | Entry | Dynamite | $9,500 |

The cheapest personal kit costs **$6,035**. With dynamite, a solo player needs **$15,535** in total. All purchases carry over. The Lined Vest won’t qualify. Camera Hack is separate from Intel I.

The briefing counts ready players for each item. Select **Get** on the missing item to open its shop page. Guests can do this from their own garage monitor. The bank fits the mask and a qualifying vest automatically if needed.

### Opening the vault

Stand near the vault and face the door. One player holds the grip on a free hand until **Placing** fills, about half a second. A single hold sets the charge. Releasing early resets progress. The vault opens about 1.3 seconds later.

If the alarm hasn’t sounded, setting the charge caps the remaining time at **44 seconds on Relaxed, 34 on Standard or 26 on Expert**. An equipped police radio adds 20 seconds to that limit.

On Standard, the cash bundle pays $640, the bond folio $830, the pocket watch $1,100 and the gold $1,450. The two teller envelopes pay $110 and $190. These six items total **$4,320** before gear bonuses, plus whatever you find in the side rooms.

## Police response

These rules apply to timed heists. For Harbor City, see [securing shop loot](#securing-shop-loot).

Defeated enemies have a brief blood effect. Stun hits have none. Turn it off for your headset in **Settings → Blood Effects**.

Quickstop, Crown Pawn and Mercer Bank have outdoor patrols. A patrol sighting, an expired timer, a completed call or a bank alarm brings police. Your take never triggers a heist alarm. When **Police Alerted** appears, a siren builds as two cars approach. Officers join the pursuit after eight seconds.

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

![Gear Shop categories and weapon inspection stand](media/gear-shop.png)

A new heist profile starts with **$180**, a compact pistol and a **free basic crowbar**. The optional $180 **Crowbar Upgrade** halves the crew’s pry time when equipped.

On the larger monitor, open **Gear Shop** and choose a category on the left. Tap an item’s tile for details. **Inspect** rotates the display. **Buy** shows the item, price and remaining balance. Choose **Confirm** to pay or **Cancel** to go back. Progress saves on the headset.

| Weapons | Price | Tools and entry gear | Price |
| --- | ---: | --- | ---: |
| Compact pistol | Included | Crowbar upgrade | $180 |
| Stun gun | $950 | Police radio, +20 s | $640 |
| Pulse SMG | $1,450 | Grip pads, 30% shorter pickups | $670 |
| Comet | $2,300 | Runners, 12% faster | $780 |
| Kestrel | $3,200 | First aid kit, +50 crew HP | $1,100 |
| Viper rifle | $4,800 | Large duffel, +20% payout | $2,600 |
| M4 carbine | $6,400 | Lockpick | $75 |
| Light machine gun | $9,800 | Glass cutter | $340 |
| Minigun, five stars at Glass Court required | $45,000 | Dynamite | $9,500 |

**Armor** increases the crew’s shared health. Only the strongest equipped vest counts. Add a first aid kit for another 50 HP, up to **215 HP** with Heavy Armor.

| Armor | Price | Crew HP bonus | Qualifies for Mercer |
| --- | ---: | ---: | --- |
| Lined Vest | $1,650 | +25 | No |
| Reinforced Armor | $4,200 | +45 | Yes |
| Heavy Armor | $7,800 | +65 | Yes |

**Parts** belong to the equipped weapon. You can remove and refit them for free. Switching weapons restores each weapon’s saved parts. Buying the same part for another weapon costs the full price.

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

**Outfit** offers six jackets, four lens colors and four glove finishes. Choose **Accessories** for glasses ($560) or a ski mask ($35). The grapple rope ($3,900) is reserved for a future job.

Use **Settings** to adjust menu music, sound effects, blood effects, snap turn angle and vibration. Music continues across menu pages and fades at the start of the job.

## Installing updates

To update manually, install [BigBuckz.apk from Releases](https://github.com/N0VALID/BigBuckz/releases) over your existing copy. Keep the app installed to preserve your progress in both modes.

The game also checks for new releases at startup. **Update** downloads the APK and verifies its release digest, package name, version and signing certificate. Quest asks for confirmation before installation. If the installer doesn't open, look in **Files → Downloads** for the versioned APK. Choose **Later** to keep playing. The exact installation options depend on the headset's software and permissions.

This is a playtest. Headset performance, controller alignment and the Android installation prompt still need verification on a physical Quest.

## Credits

Built with [Godot](https://godotengine.org/license/) and [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors). Includes [Poly Haven](https://polyhaven.com/license) CC0 models and materials. Barlow Condensed and IBM Plex Mono use the SIL Open Font License.
