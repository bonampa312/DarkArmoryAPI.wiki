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


### Dark Souls 1 Weapons JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "weapon_type": <string>,
  "weight": <string>,
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "stability": <string>,
  "attack_type": <string>,
  "range": <string>(Optional for bows and crossbows),
  "critical": <string>,
  "base_damage": {
    "magical_adjust": <string>(Optional for flames, catalysts and talismans),
    "physical": <string>,
    "magic": <string>,
    "lightning": <string>,
    "fire": <string>
  },
  "requeriments": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  },
  "bonuses": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  }
  "defenses": {
    "physical": <string>,
    "magic": <string>,
    "lightning": <string>,
    "fire": <string>
  }
}
```

### Dark Souls 2 Weapons JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "weapon_type": <string>,
  "weight": <string>,
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "stability": <string>,
  "attack_type": <string>,
  "range": <string>(Optional for bows and crossbows),
  "critical": <string>,
  "effect": <string>,
  "base_damage": {
    "magical_adjust": <string>(Optional for flames, catalysts and talismans),
    "physical": <string>,
    "magic": <string>,
    "dark": <string>,
    "lightning": <string>,
    "fire": <string>
  },
  "requeriments": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  },
  "bonuses": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  }
  "defenses": {
    "physical": <string>,
    "magic": <string>,
    "dark": <string>,
    "lightning": <string>,
    "fire": <string>
  }
}
```

### Dark Souls 3 Weapons JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "weapon_type": <string>,
  "weight": <string>,
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "stability": <string>,
  "attack_type": <string>,
  "range": <string>(Optional for bows and crossbows),
  "critical": <string>,
  "skill": {
    "name": <string>,
    "description": <string>
  }
  "base_damage": {
    "magical_adjust": <string>(Optional for flames, catalysts and talismans),
    "physical": <string>,
    "magic": <string>,
    "dark": <string>,
    "lightning": <string>,
    "fire": <string>
  },
  "aditional_damage": {
    "bleed": <string>,
    "poison": <string>,
    "frost": <string>
  },
  "requeriments": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  },
  "bonuses": {
    "strength": <string>,
    "dexterity": <string>,
    "intelligence": <string>,
    "faith": <string>
  }
  "defenses": {
    "physical": <string>,
    "magic": <string>,
    "dark": <string>,
    "lightning": <string>,
    "fire": <string>
  }
}
```