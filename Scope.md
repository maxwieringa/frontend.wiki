# Scope

Een scope bepaalt tot welke variabels je toegang hebt. Javascript kent twee soorten scopes, global scope en local scope. Global scope is buiten functies en {} om. Wanneer je globaal een variabel gedeclareerd hebt heb je toegang tot deze variabel in alle functies. Als je variabels in de global scope hebt kunnen er botsingen komen met de namen. Twee variabels kunnen niet dezelfde naam hebben in de global scope.

<img width="177" alt="Screenshot 2020-06-28 at 00 51 34" src="https://user-images.githubusercontent.com/51541543/85933635-8959d000-b8d9-11ea-91b8-d238b05c4917.png"> 

Variabels die in een specifiek stukje code gebruikt kunnen worden zijn in de local scope. Er zijn twee soorten local scopes, function scope en block scope. Wanneer je een variabel in een functie declareert dan zit deze in de function scope. En kan deze alleen binnen de functie gebruikt worden. 

<img width="188" alt="Screenshot 2020-06-28 at 00 52 54" src="https://user-images.githubusercontent.com/51541543/85933643-b908d800-b8d9-11ea-9282-0fbe788e6b9f.png">

Block scope is wanneer je een variabel declareert binnen {} met const of let. Je kan de variabel alleen binnen de {} gebruiken. 

<img width="189" alt="Screenshot 2020-06-28 at 00 58 29" src="https://user-images.githubusercontent.com/51541543/85933707-84495080-b8da-11ea-820d-bddd1d29fbb1.png">


## Bronnen

Liew, Z. (2019, 16 januari). JavaScript scope and closures. CSS-tricks. https://css-tricks.com/javascript-scope-closures/