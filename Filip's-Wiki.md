# Week 1 en 2 - 12 en 26 februari
## Oriënteren en begrijpen, Prototypen en uitwerken
In de eerste weken was het eigenlijk vooral opstarten met het project. Ik maakte kennis met Node.js, EJS en GIT. Deze weken had ik ook samen met Lorenzo de eerste opzet gebouwd voor onze server zoals de package requirements en de nodige middleware. De eerste packages die we hadden geïnstalleerd waren Express en Nodemon. Express is een eenvoudige manier om HTTP requests af te handelen en Nodemon was erg handig voor het draaien van onze server, omdat die automatisch je server herstart als je wijzigingen hebt toegepast. Als view Engine is ons aangeraden om EJS te gebruiken, omdat dat makkelijk te begrijpen is. Met deze basis zijn we begonnen om verder te werken aan onze server.

## Verbeelden en Conceptualiseren
De eerste weken gingen we met ons nieuwe team zitten om te kijken wat we gingen doen voor onze website. We kwamen er samen erg snel achter dat we allemaal houden van muziek en daarom wilde we graag iets doen met dat onderwerp. Uiteindelijk kwamen we op het idee om een website te maken waar je nieuwe muziek kan ontdekken en waar je nieuwe mensen kan ontmoeten met dezelfde muzieksmaak. Op de website kan je dan zoeken en filteren tussen een grote lijst met nummers, die leuk vinden en vervolgens op een andere pagina mensen vinden met dezelfde muzieksmaak.

## Samen ontwerpen
In het begin heb ik veel met de hele klas samen gewerkt, omdat veel mensen, waaronder ik zelf, veel vragen hadden over Node en de andere technieken. Ook hebben we binnen ons eigen team een taakverdeling gemaakt voor de verschillende componenten van onze website. Hier kwam uit dat ik de functies ging maken om te registreren en je profiel te bewerken. Lorenzo zou zich dan bezig houden met het inloggen, de lijst met nummers en de lijst met gebruikers. 

# Week 3 en 4 - 26 februari en 4 maart
## Oriënteren en begrijpen
Deze weken gingen we echt aan de slag met de website en de database en maakten we kennis met de JSON datastructuur. Als database hebben we ook een JSON gebaseerde database van MongoDB. Het alternatief was een SQL database, maar dat zou te lastig zijn om onder de knie te krijgen in de tijd die we hadden. In het begin was het een beetje lastig om uit te vogelen hoe MongoDB werkte, maar ik had het gelukkig al snel door. 

Ook moesten we de wachtwoorden van de gebruikers natuurlijk veilig opslaan. We hebben gekeken naar wat de veiligste en eenvoudigste manier was om een wachtwoord te versleutelen, en hier was de Bcrypt NPM module uit gekomen. Deze module is erg veilig, omdat het wachtwoord direct wordt versleuteld en opgeslagen in de database. Vervolgens wordt het wachtwoord nooit meer ontcijfert, maar checkt Bcrypt bij het inloggen of het ingevoerde wachtwoord overeenkomt met het versleutelde wachtwoord in de database. 

Verder hadden we ook geleerd over input sanitization. Dit houdt in dat ingevulde waarden van een formulier eerst worden gecheckt op vreemde patronen/tekens voordat het verwerkt wordt, om zo te voorkomen dat er code kan worden geïnjecteerd in je server. Hiervoor hebben we de NPM module XSS gebruikt.

## Prototypen en uitwerken
Ik was deze weken bezig om de registreer pagina werkend te maken en vervolgens een nieuw account toe te voegen aan de MongoDB. Hiervoor moest ik wel weer even opzoeken hoe HTML formulieren ook alweer werkten, maar dat bleek niet zo lastig te zijn. Het was ook erg eenvoudig om de Bcrypt en XSS modules te gebruiken. 

```javascript
const formEmail = xss(req.body.email)
const formPassword = xss(req.body.password)
const formName = xss(req.body.name)
const hashedPassword = bcrypt.hashSync(formPassword, saltRounds);
```

Om de MongoDB privé te kunnen houden mochten de inloggegevens van de database niet in onze code staan. Daarom hebben we gekozen om de dotENV module te gebruiken. Dit is een extern bestand met alle privé gegevens er in die nodig zijn om bij de database te komen. Dit bestand staat dan in de .gitignore waardoor die gegevens niet naar Github worden geupload.

## Verbeelden en conceptualiseren
Uiteindelijk had ik een stuk meer informatie nodig van de gebruiker om een goed profiel te bouwen. Daarom moest er nog een extra pagina komen om de informatie toe te voegen die er nog nodig was bestaande uit een profielfoto, een beschrijving van jezelf en de genres die je leuk vindt. Dit had wel allemaal op één pagina gekund, maar dan zou het een te lang formulier worden voor de gebruiker. Daarom heb ik er voor gekozen om dit op te splitsen in twee formulieren. 

## Samen ontwerpen
We hebben ook geëxperimenteerd met het werken met branches. In het begin ging het nog wel om met zijn allen te werken in de main branch, maar later zou dit zeker problemen gaan opleveren. Daarom had iedereen zijn eigen branch met zijn eigen updates gemaakt. Dit ging alleen niet zo heel fijn, omdat je op die manier niet direct de aanpassingen van iemand anders had. Hierdoor moesten we vaak wachten op elkaar, en werd het uiteindelijk erg onoverzichtelijk als we branches wilden mergen. Daarom gingen we verder met een andere branch-strategie. Nu gingen we namelijk per functie een nieuwe branch aanmaken en deze zo snel mogelijk weer mergen en sluiten om grote verschillen tussen de branches te voorkomen. Dit werkte nog steeds niet helemaal perfect, maar in ieder geval wel een stuk beter. 

## Evalueren
Nadat ik de code had getypt, heb ik het gemerged met de main branch. Hierdoor kon iedereen een account aanmaken voor de website. Dit ging in de eerste instantie goed, maar soms waren er wel een paar foutjes. Ook kwamen we erachter dat de gebruiker geen feedback krijgt als er wat fout ging, meestal crashte in dat geval de hele server. 

# Week 5 en 6 - 11 en 18 maart
## Oriënteren en begrijpen
Deze weken heb ik veel voortgang geboekt met het registreren en het profiel aanmaken. Deze functies zijn nu klaar. Voor deze functies heb ik voor het eerst session storage, Multer en checkbox-values gebruikt. In het begin kwam ik er nog niet uit hoe ik de rest van het profiel moest invullen op een aparte pagina en hoe de gebruiker überhaupt blijft ingelogd. Hiervoor hebben Lorenzo en ik gekeken naar wat het handigste is en dat bleek session storage te zijn. Hiervoor moesten we nog de express-session module installeren op onze server. 

Ook wist ik niet waar ik de afbeeldingen kon opslaan die de gebruiker kan uploaden als profielfoto. Deze kan namelijk niet in de MongoDB, omdat die database enkel JavaScript objecten kan opslaan en geen bestanden. Uiteindelijk hebben we besloten om deze nog lokaal op te slaan, omdat we geen tijd hadden om een extra database te koppelen. Deze afbeeldingen hebben we opgeslagen via de Multer module. Deze zorgt er voor dat een bestand uit een HTML formulier kan worden opgeslagen in de bestanden van de server.

## Samen ontwerpen
Er was wel een probleem met Multer. De module sloeg de afbeeldingen goed op met de naam die we hadden doorgegeven, maar de file-extension werd niet toegevoegd aan de naam, waardoor de afbeeldingen niet gebruikt konden worden. Daarom had ik aan Chris gevraagd hoe hij dat had gedaan en hij tipte mij om de Path module te gebruiken. Deze kan er voor zorgen dat de oorspronkelijke file-extension alsnog kan worden toegevoegd aan de naam van het bestand, zodat het een bruikbare foto is.

## Prototypen en uitwerken
Uiteindelijk heb ik Multer en Path samen gebruikt om de afbeeldingen goed op te kunnen slaan. Dat heb ik op de volgende manier gedaan. 

```javascript
const storage = multer.diskStorage({
  destination: function (req, file, cb) {
    cb(null, 'public/images/users/')
  },
  filename: function (req, file, cb) {
    cb(null, req.session.userID + path.extname(file.originalname));
  }
});

app.post('/profiel-aanmaken', upload.single('profilephoto') , async (req,res) => {
```

Uiteindelijk werd vervolgens in de MongoDB het pad naar de afbeelding opgeslagen. Hierdoor kan je makkelijk de afbeelding ophalen in het EJS bestand. 

Het was ook heel erg makkelijk om session storage te gebruiken. Uiteindelijk konden we gewoon een variabele maken en aanroepen door alleen `req.session` voor de naam te zetten.

## Evalueren
Uiteindelijk heb ik ook deze code weer getest met mijn hele team. Nadat ook zij de modules hadden geïnstalleerd hebben we het getest met grote en kleine bestanden en met verschillende bestandsextensies. Dit werkte super en ging nooit mis. Dat was uiteindelijk juist wel een probleempje, omdat nergens in de code werd gecheckt of er wel een afbeelding werd geüpload als bestand. 

# Week 7 - 25 maart
## Oriënteren en begrijpen
Deze week ging ik aan de slag met het maken van de profiel-bewerken pagina. Dit is een pagina waar je alles van je profiel kan aanpassen. Deze pagina bestond uit 5 kleine formuliertjes, die allemaal een eigen route zouden moeten krijgen. Dit was nog best wel makkelijk. Wel liep ik tegen een probleem aan toen ik de route moest maken om je profielfoto aan te passen. De oude profielfoto moest namelijk eerst verwijderd worden dacht ik. Daarom ging ik online op zoek naar manieren om dit te doen. Toen kwam ik uit bij de FS (file system) module. Daarmee kon ik bestanden verwijderen, maar liep ik weer tegen een probleem aan. De Multer module upload al direct als eerste bij het post-request de nieuwe afbeelding. Daarom kon ik niet de oude afbeelding verwijderen voordat de nieuwe al werd geüpload. Toen kwam ik er wel achter dat Multer bestanden kan overschrijven als ze dezelfde naam krijgen. Daarom heb ik FS uiteindelijk laten zitten en laat ik Multer elke keer de oude foto overschrijven. Dit heeft alleen wel het probleem dat de oude foto nooit wordt verwijderd als het nieuwe bestand een andere file-extension heeft. Dan heeft het namelijk een nieuwe naam.

## Verbeelden en conceptualiseren
Bij de profiel-bewerken pagina moest de gebruiker natuurlijk ook feedback krijgen als de gebruiker iets had aangepast. Daarom heb ik ook gecodeerd dat er bij elke aanpassing via de session storage een bevestigingsbericht wordt meegegeven. Die kort te zien is op de pagina.

## Prototypen en uitwerken
Het aanmaken van de routes voor het bewerken van het profiel ging vrij gemakkelijk. Wel was het elke keer weer een uitdaging om een nieuwe variabele toe te voegen aan de EJS pagina. Je kreeg namelijk vaak errors, omdat de variabele nergens declared zou zijn. Daarom heb ik bij elke get-route in de server.js een regel code toegevoegd per variabele zodat die altijd aangemaakt is, maar met een lege waarde, bijvoorbeeld zo: `const foutmelding = null`.

Deze foutmelding kreeg je ook vaak bij de match-pagina of de profiel-pagina van een andere gebruiker, als deze bijvoorbeeld nog geen mensen had gevolgd of nummers had geliked. Omdat die array dan nog niet zou bestaan. Daarom heb ik bij de registreer route toegevoegd dat elk nieuw account al direct een lege variabele krijgt voor alle waarden die gebruikt kunnen worden in onze website. Hierdoor kregen we die foutmeldingen ook niet meer.

```javascript
 coll.insertOne({
          email: formEmail,
          password: hashedPassword,
          name: formName,
          birthdate: formBirthdate,
          likes: [],
          followers: [],
          following: [],
          profilePicturePath: "",
          genres: [],
          description: ""
        })
```
## Samen ontwerpen
Voor deze functies werkte ik nauw samen met het hele team, omdat we veel moesten communiceren hoe alles werd gecodeerd en hoe dat er dan uit zou komen te zien. Ik heb veel samengewerkt met Binc voor de profiel-bewerken pagina, zodat alle formulieren zouden werken en de juiste code zou zijn geschreven voor de foutmeldingen. Met Tjeerd heb ik veel gecommuniceerd voor de front-end kant van de profiel-aanmaken pagina en met Lorenzo veel over de back-end kant van de database, omdat het belangrijk is dat op dezelfde manier wordt gebruikt over de hele website.

## Evalueren
Ook deze code is weer goed getest, ook omdat we nog veel accounts moesten maken om onze website een beetje te vullen. Dit konden we wel via de website van MongoDB doen, maar uiteindelijk was het makkelijker om dit via de website zelf te doen.

# Week 8 - 1 april
## Oriënteren en begrijpen
Deze week stond bijna volledig in het teken van de puntjes op de i zetten en bugfixen. Er waren nog een aantal dingen op de website die niet helemaal af waren, of waar er nog dingen misten. Die hebben we deze laatste week allemaal opgepakt. Ook moest ik een functie inbouwen voor wachtwoordvereisten. Dit deed ik met behulp van de Express Validator module. Met deze module kan je allemaal eisen stellen aan een bepaalde input. Deze ‘validation rules’ deed dit eerst in een extern JSON bestand, maar dit werkte niet goed genoeg dus heb ik uiteindelijk de validation rules in het server.js bestand zelf gedaan. Dit werkte een stuk beter. 

## Verbeelden en conceptualiseren
Ik liep wel tegen een paar problemen aan toen ik de validator wilde testen. Als je wachtwoord niet aan één van de eisen voldoet, dan wordt er niet doorgegeven welke eis dat is. Daarom wilde ik eigenlijk nog een dynamisch lijstje met alle eisen toevoegen aan de front-end kant, met dat elke eis apart groen wordt als het wachtwoord er aan voldoet. Hier hadden we echter helaas geen tijd meer voor om dit helemaal werkend te krijgen. Daarom heb ik voor nu alleen een lijstje met alle eisen toegevoegd aan de webpagina. Ook heb ik foutmeldingen toegevoegd bij het registreren en inloggen. Als er iets niet klopt krijg je nu een melding op de website te zien dat bijvoorbeeld dat email-adres al wordt gebruikt, of het wachtwoord niet sterk genoeg is.

Ook heb ik aangepast hoe je eigen profiel eruit ziet. Daar staat nu een bewerk-knop in plaats van een volg-knop, kan je zien hoe veel accounts je volgt en is de betiteling aangepast naar ‘jij’ in plaats van de voornaam. Verder staat er ‘volgt jou’ bij alle gebruikers die jou volgen en heb ik er voor gezorgd dat er staat ‘1 volger’ in plaats van ‘1 volgers’. Ook is er een zero-state als nog geen enkele gebruiker een nummer heeft geliked. Deze week zijn er dus nog een hoop kleine aanpassingen aan de website bijgekomen. 

## Prototypen en uitwerken
Voor al deze kleine aanpassingen heb ik veel in de EJS bestanden zelf gewerkt. Zo heb ik er bijvoorbeeld voor gezorgd dat volger/volgers en ‘volgt jou’ goed wordt weergegeven:
```ejs
<p><%= users[i].followers.length %> 
<% if (users[i].followers.length == 1) { %>
volger
<% } else { %>
volgers
<% } %>
<% if (users[i].following.includes(userID)) { %>
- volgt jou </p>
<% } else { %>
</p>
<% } %>
```
## Samen ontwerpen, Evalueren
Ook deze week werkten we weer allemaal nauw samen om alle bugs op te lossen en functies aan te vullen. We gingen er samen goed voor zitten, liepen de website helemaal door en maakten nog een lijstje met een taakverdeling van alles wat nog aangevuld en opgelost moest worden. Dit lijstje werkten we allemaal af en we hielden ook goed app-contact over wat er was gedaan en wat er nog gedaan moest worden. Dit allemaal zorgde er voor dat we alles op tijd en goed af kregen.

# Reflectie
Uiteindelijk vond ik dit een best leuk project. Ik ben blij dat ik het heb gedaan en dat ik nu ook wat van de back-end kant af weet, ook al ben ik liever een front-ender. Ik had snel de nieuwe technieken door van Node, EJS, MongoDB en GIT. Ik ben trots op wat we als team hebben neergezet en hoe we hebben samengewerkt. 

Als ik nog meer tijd had, dan had ik graag alle functies nog net even wat mooier afgewerkt, bijvoorbeeld die dynamische wachtwoordvereisten, een externe database voor alle profielfoto’s en wat extra functies in het algemeen voor de website. Ook had ik graag nog willen werken met API’s van andere bedrijven van bijvoorbeeld Spotify om zo een preview te kunnen laten horen van alle nummers. 

Ik vond het wel jammer dat back- en front-end zo waren gescheiden van elkaar, omdat ik graag ook nog front-end had willen doen. Ik had mij graag nog wat meer bezig willen houden met het design van de website en wat HTML/CSS willen coderen. Ook had ik ook wel wat meer kennis op willen doen van client-side JavaScript, voor bijvoorbeeld animeren. Toch ben ik blij dat ik nu ook deze back-end kennis heb, omdat ik nu ook weer een wat breder beeld heb van webdevelopment.