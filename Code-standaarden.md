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
Voor de database maken we gebruik van MongoDB. Met Compass kunnen we de ingevoerde data zien.

![Screenshot_2020-04-14_at_21 55 10](https://user-images.githubusercontent.com/60734114/79268287-d01f5880-7e9a-11ea-8840-a91d552cfec5.png)


## templating engine
We maken gebruik van de EJS templating engine. Waardoor we javascript en html in een bestand kunnen combineren.

<img width="516" alt="Screenshot 2020-04-14 at 22 00 42" src="https://user-images.githubusercontent.com/60734114/79268755-93a02c80-7e9b-11ea-961e-c83827024085.png">


