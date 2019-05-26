The database behind the app is structured around users. Each user gets an unique ID when they create an account.
With this ID the database assigns values to this collection.



The scheme looks as follow : 

```
_id : 5cc0508272e29c0a0cc8fcea
username : "Vera"
password : "2"
firstName : "Vera"
lastName : "Kessel"
beers : Array
→ 0 : Object
→ → beer : Object
→ → → bid : "30318"
→ → → name : "IJwit"
→ → → img : "https://untappd.akamaized.net/site/beer_logos/beer-30318_48d73_sm.jpeg"
→ → → description : "A full-bodied, Amsterdam wheat beer that is dangerously ‘moreish’. Sli..."
→ → → brewery : "Brouwerij 't IJ"
__v : 0

```

And in my code it looks like this : 

```
const userSchema = new Schema({
    _id: ObjectId,
    username: String,
    password: String,
    firstName: String,
    lastName: String,
    beers: Object
});
```
