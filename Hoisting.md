# Hoisting

Hoisting is de kenmerk van javascript waarbij declaraties naar het begin van een scope worden gebracht. Dit kan de global scope of local scope zijn. Je kan dus een functie of variabel gebruiken voordat deze functie of variabel gedeclareerd is. 

<img width="258" alt="Screenshot 2020-06-28 at 01 03 42" src="https://user-images.githubusercontent.com/51541543/85933767-3d0f8f80-b8db-11ea-8ef6-60b7edea42a9.png">

In dit voorbeeld wordt hoistedFunction geroepen voordat het gedeclareerd is. Doordat declaraties naar het begin van een scope gebracht worden mag dit dus gewoon. Binnen hoistedFunction wordt hoistedVariabel gebruikt voordat het gedeclareerd is. Hetzelfde geld voor de function scope. Je kan alleen niet hoistedVariabel buiten de functie hoisten omdat dit niet de juiste scope zou zijn. 

## Bronnen

Hoisting. (2019, 23 maart). MDN-webdocumenten. https://developer.mozilla.org/nl/docs/Glossary/Hoisting
