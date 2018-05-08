Skins are textures that can be put onto weapons. A skin could be shared across multiple weapons, or only belong to a single weapon.

## File Structure

All skins follow the `item_AB_CDEFG` format where A, B, C, D, E, F and G are all numbers*.

* AB: The type of item. In the case of weapon skins, this will always be "00".
* C: Rarity.
  * "0": The base skin (or no skin).
  * "2": All skins except under legendary.
  * "3": Legendary skins. 
* DE: The skin id (skinId).
* FG: The weapon id (weaponId).

\* This does not apply to the Training M4. See the Training M4 section for more information.