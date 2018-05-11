#        RINGS
##    URL: [https://darkarmory-api.herokuapp.com](https://darkarmory-api.herokuapp.com/)


    GET: finds all rings
    POST: creates a new ring

*    Dark Souls 1: "/ds1/rings"
*    Dark Souls 2: "/ds2/rings"
*    Dark Souls 3: "/ds3/rings"


    GET(by ID): finds a ring by id
    PUT: update a ring by id
    DELETE: deletes a ring by id
 
*    Dark Souls 1: "/ds1/rings/:id"
*    Dark Souls 2: "/ds2/rings/:id"
*    Dark Souls 3: "/ds3/rings/:id"

### All Dark Souls Rings JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "weight": <string>,
  "description": <string>,
  "effects": [<string>],
  "game": <string>
}
```