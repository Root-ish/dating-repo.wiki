## Session import 

I added the  [express-session  -  npm](https://www.npmjs.com/package/express-session) library for setting user sessions. Users can experience empty states and such using this library. 

```
const session = require('express-session')
router.use(session({
  resave: false,
  saveUninitialized: true,
  secret: process.env.SESSION_SECRET
}))
```

Creating sessions on the home page looks like this : 

```
req.session.user = user;
```

And on the home.ejs

```
<% if (user) { %>
...
<% } else { %>
<h3 class="empty__text">Start adding beers and swiping</h3>
<% } %>
```