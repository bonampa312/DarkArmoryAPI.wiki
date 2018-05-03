# Welcome to the DarkArmoryAPI wiki!

### Dark Souls 1 Weapons JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "weapon_type": <string>,
  "weight": <string>,
  "description": <string>,
  "image_url": <string>,
  "locations": <string>,
  "stability": <string>,
  "attack_type": <string>,
  "critical": <string>,
  "base_damage": {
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
  "locations": <string>,
  "stability": <string>,
  "attack_type": <string>,
  "critical": <string>,
  "effect": <string>,
  "base_damage": {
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
  "locations": <string>,
  "stability": <string>,
  "attack_type": <string>,
  "critical": <string>,
  "skill": {
    "name": <string>,
    "description": <string>
  }
  "base_damage": {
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