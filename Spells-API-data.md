#        SPELLS
##    URL: [https://darkarmory-api.herokuapp.com](https://darkarmory-api.herokuapp.com/)


    GET: finds all spells
    POST: creates a new spell
 
*    Dark Souls 1: "/ds1/spells"
*    Dark Souls 2: "/ds2/spells"
*    Dark Souls 3: "/ds3/spells"


    GET(by ID): finds a spell by id    
    PUT: update a spell by id
    DELETE: deletes a spell by id

*    Dark Souls 1: "/ds1/spells/:id"
*    Dark Souls 2: "/ds2/spells/:id"
*    Dark Souls 3: "/ds3/spells/:id"


### All Dark Souls Spells JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "spell_type": {
    "name": <string>
  },
  "description": <string>,
  "locations": [<string>],
  "image_url": <string>,
  "slots": <integer>,
  "uses": <integer>, (Only in DS1 and DS2)
  "focus_points": <integer>, (Only in DS3)
  "requeriments": {
    "strength": <integer>,
    "dexterity": <integer>,
    "intelligence": <integer>,
    "faith": <integer>
  }
}
```