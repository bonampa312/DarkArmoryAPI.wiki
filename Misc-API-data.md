#        MISC
##    URL: [https://darkarmory-api.herokuapp.com](https://darkarmory-api.herokuapp.com/)


    GET: finds all miscs
    POST: creates a new misc

*    Dark Souls 1: "/ds1/miscs"
*    Dark Souls 2: "/ds2/miscs"
*    Dark Souls 3: "/ds3/miscs"


    GET(by ID): finds a misc by id
    PUT: update a misc by id
    DELETE: deletes a misc by id
 
*    Dark Souls 1: "/ds1/miscs/:id"
*    Dark Souls 2: "/ds2/miscs/:id"
*    Dark Souls 3: "/ds3/miscs/:id"

### All Dark Souls Miscs JSON schema:
```javascript
{
  "_id": <ObjectId>,
  "name": <string>,
  "image_url": <string>,
  "locations": [<string>],
  "description": <string>,
  "effects": [<string>]
}
```