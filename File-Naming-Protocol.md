**Definition:** Skins are textures that can be put onto weapons. A skin could be shared across multiple weapons, or only belong to a single weapon.

## Filename Format

All image files follow the `item_AB_CDEFG` format where A, B, C, D, E, F and G are all numbers. All images in the Primary category (AB = "00") follow the following format:

* **AB:** The category of item.
* **C:** Rarity (or level) 
* **DE:** The skin id (skinId).
* **FG:** The weapon id (weaponId).

No other categories follow this format. 

## Codes
The codes for C, DE, and FG are for the Primary category (AB = 00) only.

### Categories (AB)
* 00 - Primary
* 01 - Secondary
* 02 - Equipment (lethal)
* 03 - Equipment (tactical)
* 04 - Knives
* 05 - Weapon Attachments
* 07 - Bullet modifiers
* 08 - Perks (1st slot)
* 09 - Perks (2nd slot)
* 10 - Perks (3rd slot)
* 11 - Drones (and random text)
* 14 - Character avatars
* 15 - Dog Tag (emblem)
* 16 - Dog Tag (title)
* 17 - Dog Tag (backgrounds)
* 19 - Clan Emblems
* 21 - Helmets
* 22 - Shoulder Pads
* 23 - Goggles and Masks
* 24 - Shirts
* 25 - Gloves
* 26 - Vests
* 28 - Pants
* 29 - Backpacks
* 30 - Emotes
* 92 - Boosts
* 94 - Name change and misc
* 98 - Loot crates and purchases

### Rarities (C)
* 0: The base skin (or no skin).
* 2: All skins less than or equal to "Advanced" (Common, Uncommon, Advanced).
* 3: All skins above "Advanced" (Special, Rare, Epic, Unknown).

### Skin Ids (DE)
* Non Special Skins: 
  * 00 - Woodland
  * 01 - Digital
  * 02 - Desert
  * 03 - Arctic
  * 04 - Multi-cam
  * 05 - Blue
  * 06 - Red (not in game)
  * 07 - Leopard
  * 08 - Tiger
  * 09 - Zebra
  * 10 - Snake
  * 11 - Alligator
  * 12 - Gold (and some outliers not in game)
  * 13 - Rainbow (not in game)
  * 14 - Cartoon && Zigzag (and Naver skin outliers)
* Special Skins:
  * They're honestly all over the place, there is no system (that I've found).

### Weapon Ids (FG)
#### Primary (AB = 00)
* M4 - Training M4 (See [Training M4](#training-m4))
* 01 - AK-12
* 02 - G36C
* 03 - Famas
* 04 - M4A1
* 05 - Aug
* 06 - AK47
* 07 - SA58 OSW
* 08 - M39 EMR
* 09 - ARX160
* 10 - SG553
* 11 - AR57
* 12 - K2C
* 13 - SCAR-H
* 14 - HK417
* 15 - TAR-21
* 16 - MSBS 556B
* 17 - MP7A1
* 18 - P90 TR
* 19 - PP-90M1
* 20 - MP5 A5
* 21 - Vector
* 22 - PP-2000
* 23 - PDR-C
* 24 - MP9
* 25 - DSR-1
* 26 - SVD
* 27 - Blaser R93
* 28 - CF-X50
* 29 - Ultimax 100
* 30 - MG3
* 31 - PKP
* 32 - MK46
* 33 - PSG
* 34 - AN-94
* 35 - LWRC 45

#### Secondary (AB = 01)
* 36 - TAC-OPS
* 37 - Python
* 38 - Desert Eagle
* 39 - Jackhammer
* 40 - SPAS-12
* 41 - KARD
* 42 - Combat Crossbow
* 43 - Px4 Storm
* 44 - EMP Launcher
* 45 - M320 GLM
	
## Training M4
The Training M4 is a special gun because it is not technically a gun you can equip yourself. In order to use the Training M4, you must let a weapon degrade completely, and use that gun in game. When you try to use a complete broken gun, it will be switched out for the Training M4.

The Training M4 does not have any skins. Since the Training M4 does not follow the weaponId system, I have gone ahead and given it an weaponId of "M4". This is to avoid naming conflicts further down the road when new guns/skins are added to the game.
