## Object matching.

A important piece in my app is the function to match users to each other based on added beers. A way to do this, is by using the [underscore framework](https://www.npmjs.com/package/underscore).

`_.isMatch`

I tried comparing the `user.beerProfile` to others beerProfiles. This was a bit harder than I thought.

My database is build like so : 

```
beerProfile : Object
  94130 : Object
    name : "Pilsener"
    img : "https://untappd.akamaized.net/site/beer_logos/beer-94130_52756_sm.jpeg"
    bid : "94130"
```

I first select the users bid nummer : 

```
for (var i = 0; i < Object.keys(user.beerProfile).length; i++) {
    const beer = Object.values(user.beerProfile)[i]
```

Then I can use findOne() on the mongo database with the beer.bid nummer

```
const beerProfiles = db.collection('users').findOne({"beer.bid": "24893"}, done);
```
