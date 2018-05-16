# Routes
All routes are preceded by `/api`.

## Weapons
Weapon routes are preceded by `/weapons`.

### Params
* `/` - returns JSON of all weapons.
* `/:name` - returns JSON of a weapon with that name.

### Queries
* `?type=` - returns JSON of weapons of that type.
* `?category=` - returns JSON of weapons of that category.

## Skins
Skin routes are preceded by `/skins`.

### Params
* `/` - returns JSON of all skins.
* `/:id` - returns JSON of skins associated with a specific weapon's ObjectId.