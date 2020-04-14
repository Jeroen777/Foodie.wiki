Enkele quotes
``` javascript
Hoe wel 
const slug = require("slug")

Hoe niet 
const slug = require("slug")
```

Niet eindigen met ;
``` javascript
Hoe wel 
const express = require('express')

Hoe niet 
const express = require('express');
```
We gebruiken de express chain om zo alles overzichtelijk bij elkaar te houden.

``` javascript
express()
  .use(express.static('static'))
  .use(bodyParser.urlencoded({extended: true}))
  .set('view engine', 'ejs')
  .set('views', 'view')
```
We willen alle routes opsplitsen om zo de server.js overzichtelijk te houden.

We geven iedere functie een naam
``` javascript
function showMatches(req, res) {
  res.render('matches.ejs', {data: deMatches})
}
```
ESLint


## Database
Voor de database maken we gebruik van MongoDB.

## templating engine
We maken gebruik van de EJS templating engine.



