# Context

Context is de waarde van de 'this' keyword. This is een referentie naar het object waar de geëxecuteerde code op het moment mee bezig is of de functie waar het nu naar aan het kijken is. Wanneer je this in de console typt krijg je window terug wat een globaal object is. De waarde van this veranderd waar je het gebruikt. Als je het globaal gebruikt komt er dus window terug omdat window een globaal object is. Maar als je het in een nieuw object gebruikt door bijvoorbeeld: 

<img width="258" alt="Screenshot 2020-06-28 at 01 16 08" src="https://user-images.githubusercontent.com/51541543/85933957-0aff2d00-b8dd-11ea-810c-7a062e770bc2.png">

Wanneer je nu in de console kijkt krijg je te zien dat this nu de contextFunction object is. Met this kan je dus contextueel werken in javascript. Je hoeft dan niet exacte namen te noemen van het object. Als je de naam van je object veranderd dan hoef je niet this te veranderen omdat this contextueel is en niet een vast iets is.

## Bronnen

Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Towards data science. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786


