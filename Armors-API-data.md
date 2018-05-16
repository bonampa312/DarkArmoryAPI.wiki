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
  "weight": <string>,
  "description": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "poise": <string>,
  "effect": <string>,
  "defenses": {
    "physical": <string>,
    "strike": <string>,
    "thrust": <string>,
    "thrust": <string>,
    "magic": <string>,
    "lightning": <string>,
    "fire": <string>,
    "dark": <string> (Optional for dark souls 2 and dark souls 3)
  },
  "resistances": {
    "bleed": <string>,
    "poison": <string>,
    "curse": <string>,
    "frost": <string> (Optional for dark souls 3)
  }
}
```
