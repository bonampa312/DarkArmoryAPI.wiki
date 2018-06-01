#        ARMORS
##    URL: [https://darkarmory-api.herokuapp.com](https://darkarmory-api.herokuapp.com/)


    GET: finds all armors
    POST: creates a new armor
 
*    Dark Souls 1: "/ds1/armors"
*    Dark Souls 2: "/ds2/armors"
*    Dark Souls 3: "/ds3/armors"


    GET(by ID): finds an armor by id    
    PUT: update an armor by id
    DELETE: deletes an armor by id

*    Dark Souls 1: "/ds1/armors/:id"
*    Dark Souls 2: "/ds2/armors/:id"
*    Dark Souls 3: "/ds3/armors/:id"


### All Dark Souls Armors JSON schema:
```javascript
{
  "_id": <ObjectId>,
    "name": <string>,
  "weight": <float>,
  "type": <integer>, **
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "poise": <float>,
  "effects": [<string>], (Optional)
  "defenses": {
    "physical": <float>,
    "magic": <float>,
    "lightning": <float>,
    "fire": <float>,
    "dark": <float> (Only in dark souls 2 and dark souls 3)
  },
  "physical_defenses": {
    "strike": <float>,
    "thrust": <float>,
    "slash": <float>,
  },
  "resistances": {
    "bleed": <float>,
    "poison": <float>,
    "curse": <float>,
    "petrification": <float>, (Only in dark souls 2)
    "frost": <float> (Only in dark souls 3)
  },
  "requirements": {
    "strength": <integer>,
    "dexterity": <integer>,
    "intelligence": <integer>,
    "faith": <integer>
  },
}
```

** ArmorType:
1. Head
2. Chest
3. Legs
4. Hands