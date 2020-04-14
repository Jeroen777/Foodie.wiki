### Branches
Het maken van branches hebben wij op twee manieren gedaan. We hebben eerst een aantal branches gemaakt in de terminal van onze repo. Daarna was het toch iets makkelijker om de branches te maken in github zelf.

Maken van een branch in de terminal
``` terminal
git branch <naam>
```

Switchen tussen branches
``` terminal
git checkout <andere branch>
```
### Commit
Iedereen was bezig met z'n code om het proces bij te houden hebben we iedere keer commits gedaan naar github.

``` terminal
git add <bestand namen>
git commit -m "message here"
git push origin <branch naam>
```

Soms was het ook nodig om eigen code te updaten
``` terminal
git pull origin <branch naam>
```

### Issues
We gebruikte issues om bepaalde taken te verwerken en te reviewen. De issues combineerde we soms met pull requests.

### Pull request
Met de pull request wilde we de huidige code verwerken in de Development-branch. We gebruiken de Development-branch om zo eerst de code volledig te kunnen testen voordat het naar de master branch gepusht word.

### Mergen
Voordat we code met elkaar mergen, keken we eerst naar de code van elkaar. Vaak kwamen we op dit punt er ook achter dat sommige dingen conflicten met elkaar hadden.

