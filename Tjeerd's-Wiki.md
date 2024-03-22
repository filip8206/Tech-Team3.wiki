# :man_farmer: Project Tech B3
Project: Tech

Naam: Tjeerd van der Wal

Student nummer: 500937200

## Moet nog wel wat dingetjes in eigen woorden zetten, maar dit is eerste opzet, ook nog op een antal plekken duidelijk omschrijven wat ik er van he geleerd en hoe ik dit later weer kan toepassen. Ook extra documenten linken met vorbeelden. Ook de vormgeving is nog niet helemaal toppie 😿 

## :one: Week 1
In week 1 zijn we met de volgende onderwerpen mee bezig geweest:
* JavaScript *JavaScript (documenten nog linken)*
* GitHub
* Git
* Readme



### JavaScript
**1. Variabelen & constanten in JavaScript**

Met var kun je een variabele meerdere keren in dezelfde scope declareren. Het gebruik hiervan is verouderd.

Met let kan een variabele maar één keer worden gedeclareerd. De waarde is alleen maar beschikbaar in de blok code waarin hij wordt gedeclareerd. Je zegt daarom ook wel dat hij gebonden is aan een bepaalde scope. Dit wordt met name belangrijk als je functies gaat maken.

Met const declareer je een constante. Na het toekennen van de initiële waarde bij het declareren, kan de waarde van een constante niet meer veranderd worden. Het is gebruikelijk om de naam van een constante in hoofdletters te schrijven.


**2. Scope en Hoisting (nog in eigen woorden omschrijven)**

Scope in JavaScript: Scope verwijst naar de zichtbaarheid en toegankelijkheid van variabelen en functies binnen een programma. JavaScript heeft functionele scope en block scope. Variabelen gedeclareerd met var hebben functionele scope (ze zijn beschikbaar binnen de functie waarin ze zijn gedeclareerd), terwijl variabelen gedeclareerd met let en const block scope hebben (ze zijn alleen beschikbaar binnen het blok waarin ze zijn gedeclareerd).

Hoisting in JavaScript: Hoisting is een JavaScript-mechanisme waarbij variabelen en functiedeclaraties naar het begin van hun respectievelijke scopes worden "getild" tijdens de compilatiefase voordat de code wordt uitgevoerd. Dit betekent dat je variabelen kunt gebruiken voordat ze worden gedeclareerd. Variabelen gedeclareerd met var worden gehoist naar de bovenkant van hun scope, terwijl de toewijzing van de waarde op dezelfde plaats blijft. Bij functies worden de functiedeclaraties volledig gehoist, inclusief de functie-implementatie.

In het algemeen is het belangrijk om goed op de scope en het hoisting-gedrag in JavaScript te letten om onverwacht gedrag en bugs te voorkomen. Gebruik daarom let en const in plaats van var waar mogelijk om duidelijkheid en voorspelbaarheid in je code te brengen.


**3. Arrays (nog in eigen woorden omschrijven)**

Gestructureerde Gegevens: Arrays in JavaScript zijn gestructureerde gegevensstructuren die een reeks elementen van verschillende datatypen kunnen bevatten. Deze elementen kunnen getallen, strings, objecten, functies, en zelfs andere arrays zijn.

Nul-gebaseerde Indexering: Net als de meeste programmeertalen, gebruikt JavaScript nul-gebaseerde indexering, wat betekent dat het eerste element van een array wordt geïndexeerd met 0, het tweede met 1, enzovoort.

Dynamische Lengte: JavaScript-arrays hebben een dynamische lengte, wat betekent dat ze in grootte kunnen veranderen tijdens de uitvoering van het programma. Je kunt elementen toevoegen, verwijderen of vervangen zonder de grootte van de array expliciet te hoeven definiëren.

Array Methoden: JavaScript biedt een reeks handige methoden voor het bewerken, doorzoeken en manipuleren van arrays. Enkele van deze methoden zijn: push, pop, shift, unshift, slice, splice, indexOf, includes, forEach, map, filter, reduce, en vele anderen.

Iteratie en Toegang: Je kunt door een array itereren met behulp van lussen zoals for en while, of met behulp van array-methoden zoals forEach, map en filter. Je kunt ook specifieke elementen in een array opvragen met behulp van hun index.

In essentie zijn arrays in JavaScript veelzijdige datastructuren die veel verschillende soorten gegevens kunnen bevatten en een krachtig instrument vormen voor het organiseren en verwerken van gegevens in JavaScript-toepassingen.

## :two: Week 2
In week 1 zijn we met de volgende onderwerpen mee bezig geweest:
* HTTP Request
* GET Request
* POST Request
* Postman

**1. HTTP Request:**
Een HTTP (Hypertext Transfer Protocol) request is een bericht dat wordt verzonden van een client naar een server om een bepaalde actie uit te voeren of informatie op te halen. HTTP-verzoeken worden gebruikt voor communicatie tussen een client, zoals een webbrowser, en een server waarop webinhoud wordt gehost.

**2. GET Request:**
Een GET-request is een van de HTTP-methoden die wordt gebruikt om gegevens van een server op te halen. Het wordt vaak gebruikt om gegevens van een server te lezen die al bestaan, zoals het ophalen van een webpagina, een afbeelding of andere inhoud. GET-verzoeken worden vaak aangeroepen door te klikken op koppelingen of door een URL in de adresbalk van een browser in te voeren.

**3. POST Request:**
Een POST-request is ook een HTTP-methode, maar in plaats van gegevens van een server op te halen, wordt het gebruikt om gegevens naar een server te sturen om verwerkt te worden. POST-verzoeken worden vaak gebruikt wanneer gebruikersgegevens, zoals formuliergegevens, naar een server moeten worden verzonden voor verwerking of opslag. In tegenstelling tot GET-verzoeken, worden de gegevens van een POST-verzoek niet weergegeven in de URL en worden ze meestal verzonden in de body van het HTTP-verzoek.

Kortom, GET-verzoeken worden gebruikt om gegevens op te halen, terwijl POST-verzoeken worden gebruikt om gegevens naar een server te sturen voor verwerking.

**4. Postman**
Postman is een krachtige tool die wordt gebruikt voor het testen van API's en het ontwikkelen van API's. Met Postman kun je verschillende HTTP-verzoeken zoals GET, POST, PUT, DELETE en meer uitvoeren en de respons van de server bekijken. Hier zijn enkele van de belangrijkste dingen die je met Postman kunt doen:

Testen van API endpoints: Met Postman kun je HTTP-verzoeken naar je API-endpoints sturen en de reactie van de server bekijken. Dit helpt bij het controleren of je API correct werkt.

Werken met verschillende HTTP-methoden: Postman ondersteunt verschillende HTTP-methoden, waaronder GET, POST, PUT, DELETE, PATCH, en meer. Hiermee kun je alle functionaliteiten van je API testen.

## :three: Week 3
In week 3 zijn we met de volgende onderwerpen mee bezig geweest:
* Taakverdeling
* Figma
* Opzetten van VC/GitHub

**1. Taakverdeling**
Taak verdeling binnen het team gemaakt, wie gaat wat doen en wat wordt er van elkaar verwacht. Hierdoor weten we ook als er iets niet werkt of als er iemand hulp nodig heeft we elkaar snel kunnen vinden wie er  verstand van heeft.

**2. Figma**
Opzetten van Figma en eerste ontwerpen gemaakt voor onze app, zodat iedereen het zelfde idee heeft wat we gaan maken en wat we nodig gaan hebben van de frontenders en de backenders. Dit doen we in Figma omdat hier alles overzichtelijk te zien en te bewerken valt voor iedereen.

**3. Opzetten van VC/GitHub**
Met het aan aanmaken van onze gesamelikke GitHub kunnen we nu samen aan de code werken. Het opzetten hiervan duurde een tijdje voordat het bij iedereen werkt en soepeltjes liep. Hierbij werd er veel met elkaar gepraat en elkaar geholpen binne het team. 

## :four: Week 4
In week 4 zijn we met de volgende onderwerpen mee bezig geweest:
* Figma eerste wireframes
* Opzetten HTML CSS

**1. Figma eerste wireframes**
In week 4 hebben we geleerd hoe belangrijk het is om doordachte ontwerpkeuzes te maken in Figma. Door te experimenteren met kleuren, lettertypen en lay-outs hebben we ontdekt hoe we de gebruikerservaring kunnen verbeteren en een aantrekkelijk ontwerp kunnen creëren.
2. Opzetten HTML CSS

**2. Opzetten HTML CSS**
Tijdens het opzetten van HTML en CSS hebben we de basisbeginselen van webontwikkeling onder de knie gekregen. We hebben geleerd hoe we een webpagina moeten structureren met HTML en hoe we deze visueel aantrekkelijk kunnen maken met behulp van CSS. Dit omvatte het begrijpen van HTML-elementen, het toepassen van CSS-stijlen en het creëren van een responsief ontwerp.


## :five: Week 5
In week 5 zijn we met de volgende onderwerpen mee bezig geweest:
* Figma wireframes
* HTML CSS login pagina

**1. Figma wireframes**
In week 5 hebben we ons gericht op het maken van wireframes in Figma. Door onze ideeën te visualiseren voordat we ze implementeerden, konden we beter communiceren met ons team en potentiële problemen identificeren. Dit hielp ons om een duidelijk beeld te krijgen van hoe onze ontwerpen eruit zouden zien voordat we ze bouwden.

**2. HTML CSS Login pagina**
We hebben ook gewerkt aan het bouwen van een loginpagina met HTML en CSS. Dit gaf ons inzicht in hoe we formulieren kunnen maken, gebruikers kunnen verifiëren en een intuïtieve gebruikersinterface kunnen ontwerpen. We hebben ook nagedacht over privacy- en beveiligingsaspecten bij het implementeren van gebruikersauthenticatie.


## :six: Week 6
In week 6 zijn we met de volgende onderwerpen mee bezig geweest:
* CSS Login pagina
* CSS Registreren pagina
* Branches

**1. CSS Login pagina**
In week 6 hebben we onze CSS-vaardigheden verder ontwikkeld door te werken aan de vormgeving van de loginpagina. We hebben geleerd hoe we specifieke stijlen kunnen toepassen op formulierelementen en responsieve lay-outs kunnen maken. Dit stelde ons in staat om een betere gebruikerservaring te bieden door middel van visueel aantrekkelijke ontwerpkeuzes.

**2. CSS Registreren pagina**
Daarnaast hebben we een registratiepagina ontworpen met CSS, waarbij we ons concentreerden op formulierontwerp en gebruikersinteractie. We hebben geleerd hoe we een gestroomlijnd registratieproces kunnen implementeren en hebben nagedacht over aspecten van UX-ontwerp en gebruikerservaring.

**3. Branches**
Tot slot hebben we ons verdiept in het werken met branches in Git. Door branches te gebruiken konden we efficiënter samenwerken, wijzigingen beheren en onze code organiseren. We hebben geleerd hoe we branches kunnen maken, samenvoegen en conflicten kunnen oplossen, wat essentieel is voor een soepele ontwikkelingsworkflow.


## :seven: Week 7
In week 7 zijn we met de volgende onderwerpen mee bezig geweest:
* ---


  
