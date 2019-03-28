<div align="center">
 <img src=" https://upload.wikimedia.org/wikipedia/commons/thumb/9/92/Untappd.svg/250px-Untappd.svg.png" alt=“Untappd logo” width=auto height=100px>
</div>

## Untappd API

[API Documentation](https://untappd.com/api/docs)
In the app users can search for their favourite beers using the largest beer database currently available. The Untappd database. The Untappd API is a, by request only, API which has endpoints for searching, user feeds and brewery information. Due to the Untappd team being very slow on responding for API access request I initially used the [Punk API](https://punkapi.com). This is an API where it's also possible to search for beer, but isn't at all as accurate as the Untappd API.

## Usage

The API uses an CLIENTID and a CLIENTSECRET for authentication. 
```
  fetch('https://api.untappd.com/v4/' + 'search/beer?q=' + document.getElementById("searchName").value + '&client_id=' + CLIENTID + '&client_secret=' + CLIENTSECRET , {
    method: 'GET'
    })
```

I fetch the API using the method, Get. The url is edited based on the users input.

```
.then(response => response.json())
```
The response is firstly converted to an JSON array, and then it's being processed using and parsed into a list in the HTML.

```
  .then(function(data) {
    let Beers = data.response.beers.items
    document.getElementById("beer__search").classList.add("active");
    for (var i = 0; i < Beers.length; i++) {
      // console.log('<li onClick="addBeer(' + Beers[i].beer.bid + ')">' + Beers[i].beer.beer_name + '</li>');
      document.getElementById('beer_results').innerHTML +=

      '<form action="/add-beer" method="post"><img src="' + Beers[i].beer.beer_label + '"><input class="beer__name" name="beerImg" value="' + Beers[i].beer.beer_label + '"><input class="beer__bid" name="beerBid" value="' + Beers[i].beer.bid + '"><input class="beer__name" name="beerName" value="' + Beers[i].beer.beer_name + '"><h3>' + Beers[i].beer.beer_name + '</h3><button type="submit" name="button">Add</button></form>'

    }
  }
```