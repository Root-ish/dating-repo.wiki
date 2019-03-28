## Express Routing

I use [express  -  npm](https://www.npmjs.com/package/express) for routing on the web app.
For readability purposes I created a module called Routing. in the index.js : 
```
const router = require('./server/routes')
.use('/', router)
```

And in the router : 

```
const express = require('express')
module.exports = router;
```
 
## Routes

I have a few routes such as, `/`, `/sign-up`, `log-in`
to use the route I made a Get function : 
```
router.get('/sign-up', (req, res) => {
  res.render('sign-up.ejs')
});
```

And to parse variables I add `, {user: req.session.user}` to the `res.render('sign-up.ejs')`