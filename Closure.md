# Closure

Closure is een kenmerk van javascript waarbij een inner functie toegang heeft tot de variabelen van een omsluitende functie. De functie heeft toegang tot drie scopes, zijn eigen functie scope, de scope van de omsluitende functie en de global scope. 

<img width="198" alt="Screenshot 2020-06-28 at 00 37 03" src="https://user-images.githubusercontent.com/51541543/85933464-86f67680-b8d7-11ea-9348-32d9b1896c28.png">

In dit voorbeeld zijn 2 functies te zien, inner en outer. De outer functie heeft een variabel genaamd 'a' en returned de inner functie. De inner functie heeft een variabel 'b' en telt a en b bij elkaar op en logged deze in de console. De inner functie heeft toegang tot de variabel a vanwege closure. Doordat een functie toegang heeft tot alle variabelen in de omsluitende functie kan de functie in dit voorbeeld de rekensom maken.

## Bronnen

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4