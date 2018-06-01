#        WEAPONS
##    URL: [https://darkarmory-api.herokuapp.com](https://darkarmory-api.herokuapp.com/)


    GET: finds all weapons
    POST: creates a new weapon
 
*    Dark Souls 1: "/ds1/weapons"
*    Dark Souls 2: "/ds2/weapons"
*    Dark Souls 3: "/ds3/weapons"


    GET(by ID): finds a weapon by id    
    PUT: update a weapon by id
    DELETE: deletes a weapon by id

*    Dark Souls 1: "/ds1/weapons/:id"
*    Dark Souls 2: "/ds2/weapons/:id"
*    Dark Souls 3: "/ds3/weapons/:id"


### All Dark Souls Weapons JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "weapon_type": <string>,
  "weight": <float>,
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "stability": <float>,
  "attack_type": <string>,
  "range": <integer>(Optional for bows and crossbows),
  "critical": <integer>,
  "skill": {
    "name": <string>,
    "description": <string>
  }, (Only in DS3)
  "base_damage": {
    "magical_adjust": <float>(Optional for flames, catalysts and talismans),
    "physical": <float>,
    "magic": <float>,
    "dark": <float>, (Only in DS2 and DS3)
    "lightning": <float>,
    "fire": <float>
  },
  "aditional_damage": {
    "bleed": <float>,
    "poison": <float>,
    "frost": <float>
  }, (Only in DS3)
  "requeriments": {
    "strength": <integer>,
    "dexterity": <integer>,
    "intelligence": <integer>,
    "faith": <integer>
  },
  "bonuses": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  }
  "defenses": {
    "physical": <float>,
    "magic": <float>,
    "dark": <float>, (Only in DS2 and DS3)
    "lightning": <float>,
    "fire": <float>
  }
}
```