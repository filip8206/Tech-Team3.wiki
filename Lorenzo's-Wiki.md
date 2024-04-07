# Lorenzo's Wiki
Dit is de wiki van Lorenzo, hieronder beschrijf ik wat ik in elke week gedaan heb aan welke competenties

## Competenties

**A - ORIËNTEREN EN BEGRIJPEN**
> _(1) Kiest en verantwoordt passende technische oplossingen bij het ontwerp probleem_

**B - VERBEELDEN EN CONCEPTUALISEREN**
> _(1) Vertaalt het belang van eindgebruikers naar ideeën en concepten_

**C - PROTOTYPEN EN UITWERKEN**
> _(1) Combineert onderbouwd principes, conventies en best-practices op het gebied van vormgeving, interactie en techniek om een ontwerp uit te werken_

**D - EVALUEREN**
> _(1) Evalueert met belanghebbenden of het prototype beantwoordt aan randvoorwaarden_

> _(2) Is bekend met evaluatiemethoden en -technieken en zet deze in overleg in om een ontwerp te verfijnen en valideren_

**E - SAMEN ONTWERPEN**
> _(1) Geeft en herkent constructieve feedback, verwerkt feedback en vraagt hulp waar nodig_

> _(2) Werkt in teamverband, is bekend met verschillende rollen en disciplines en kan dat proces omzetten naar het vertalen van het eindproduct naar de doelgroep_

## Week 1 en 2

**A - ORIËNTEREN EN BEGRIJPEN**

Ik ben in deze weken vooral bezig geweest met het begrijpen van node.js. Ik heb een aantal packages geïnstalleerd van npm om een aantal dingen te doen, de meest belangrijke vind ik nodemon. Nodemon is een heel simpel pakketje dat ervoor zorgt dat bij een aanpassing van je server.js bestand je server opnieuw gerund wordt, dit lijkt iets heel kleins maar in de loop van een heel project is het voor een back-ender heel handig om niet steeds handmatig je server opnieuw te hoeven opstarten. Ook hebben we express geïnstalleerd, dit is een andere package die we over ongeveer de hele server gebruiken. Dat komt omdat express zorgt voor een gemakkelijke manier om http requests af te handelen, je kunt dit in vanilla doen, maar dat is onnodig ingewikkeld en zonde van onze tijd. Express en nodemon zijn zelfs zo'n handig dat het werd aangeraden door Danny en dan weet je pas echt dat een package handig is.


**B - VERBEELDEN EN CONCEPTUALISEREN**

We zijn de eerste twee weken met het team gaan zitten om duidelijk op papier te krijgen wat we precies wilden gaan maken. Uiteindelijk kwamen we uit op een website waar we gebruikers aan de hand van hun muzieksmaak andere gebruikers kunnen filteren en met gebruikers kunnen chatten. Daarvoor hebben we de volgende dingen nodig in de back-end: een database met daarin nummers, gebruikers en chats. Er zijn pagina's om te browsen en filteren op zowel gebruikers als nummers, je kunt inloggen, registreren en chatten, daar zijn natuurlijk ook allemaal pagina's voor nodig.


**C - PROTOTYPEN EN UITWERKEN**

In de back-end hebben we niet heel veel uitgewerkt de eerste twee weken, we werden vooral gebombardeerd met werkgroepen waarin we heel veel informatie tegelijk kregen en waar we opdrachten over moesten maken. Technisch gezien zijn dat prototypen, we hebben bijvoorbeeld gewerkt met een API en we gaan voor de verbinding met de database uiteindelijk ook een API gebruiken.


**D - EVALUEREN**

Dit is niet van toepassing, we hebben deze week geen prototypen gemaakt voor het uiteindelijke concept, alleen maar opdrachten en daar heb ik natuurlijk wel gekeken of die voldeden aan de eisen gelegd door de docent.


**E - SAMEN ONTWERPEN**

Ik heb de tweede week enorm veel hulp gevraagd aan zowel medestudenten als docenten, omdat ik heel veel moeite had met het begrijpen van node en NPM. Ook dacht ik steeds dat ik de werkgroep had gevolgd en dat alles werkte terwijl ik de eerstvolgende les erachter kwam dat ik enorm achter liep waardoor ik die werkgroep weer half aan het volgen was.

We hebben een taakverdeling gemaakt om te verdelen wie wat gaat doen aan de website, die ziet er als volgt uit:

Inlog     Lorenzo

Registreren      Filip    

Profiel bewerken    Filip

Nummers zien en filteren     Lorenzo

Gebruikers zien en matchen      Lorenzo


## Week 3

**A - ORIËNTEREN EN BEGRIJPEN**

Ik heb deze week niet zelfstandig georiënteerd, omdat ik alle kennis die ik nodig had voor het maken van een inlog of zelf wist of in de les behandeld is, waardoor het duidelijk was. Ik vind mijn manier van het los controleren van gebruiker en wachtwoord handiger, omdat je op die manier goed kunt laten zien aan de gebruiker of het wachtwoord niet klopt of omdat de gebruiker niet bestaat.


**B - VERBEELDEN EN CONCEPTUALISEREN**

Deze week heb ik een begin gemaakt aan het inlog systeem, om dat werkend te krijgen heb ik een aantal componenten nodig: een formulier waarop ik kan inloggen, een route op de server die de data ontvangt, vervolgens wordt er gekeken met een if-statement of de gebruikersnaam en wachtwoord uit het formulier gelijk zijn aan de gebruikersnaam en wachtwoord die lokaal opgeslagen staan (later halen we deze data uit een database). Eerst kijk ik of de gebruikersnaam klopt, daarna in dat eerste if statement kijk ik of het wachtwoord klopt. Op deze manier kun je alle combinaties van goed en fout wachtwoord/gebruikersnaam los van elkaar afhandelen.


**C - PROTOTYPEN EN UITWERKEN**

Ik heb in de vorige competentie al een beetje uitgelegd hoe ik wil dat mijn code werkt, hier is de uiteindelijke code die ik heb geschreven.

```javascript
app.post('/form', (req, res) => {
  const result = {
    username: req.body.username,
    password: req.body.password
  }

function login() {
  const db = client.db("DatabaseTechTest")
  const coll = db.collection("users")

  const uName = test
  const pWord = test
  if (username === uName) {
    //gebruiker bestaat 
      if (password === pWord) {
        // wachtwoord is correct
        res.render('correct.ejs')
      } else {
        // wachtwoord is incorrect
        res.render('form.ejs')
        res.send('wachtwoord is incorrect')
      }
  } else {
    // gebruiker bestaat niet
    res.render('form.ejs')
    res.send('de gebruiker bestaat niet')
  }
}

  login()
})
```

**D - EVALUEREN**

Ik heb mijn code aan Filip laten zien om te kijken wat hij ervan vind en Filip zei dat hij het heel handig vond van mij dat ik elke mogelijke uitkomst van het inloggen heb verwerkt in mijn oplossing.


**E - SAMEN ONTWERPEN**

Deze week hebben zijn we met het hele team even kort gaan zitten (dat was mijn idee) om te kijken wat iedereen gedaan had. We hebben een rondje gedaan en elke keer als iemand klaar was gaf de rest van het team feedback over wat ze ervan vonden, mijn feedback was dat het werkte en wel prima was. We hadden allemaal niet heel veel, maar het is pas week drie dus het was lastig om te zeggen of we wel of niet op schema lagen.


## Week 4

**A - ORIËNTEREN EN BEGRIJPEN**

We hebben gekozen om mongoDB te gebruiken voor onze database, omdat mongoDB werd aangeraden door Danny en het is ook wel handig als je aan klasgenoten vragen kunt stellen en ze weten waar het over gaat. We hadden ook een SQL database kunnen gebruiken, maar dan moeten we zelf helemaal uitvogelen hoe dat werkt en ik denk niet dat dat de meest nuttige tijdbesteding voor ons is aangezien we een hoop andere dingen te leren hebben.


**B - VERBEELDEN EN CONCEPTUALISEREN**

Voor een hoop functionaliteit van de website was een verbinding met een database onmisbaar, daarom zijn Filip en ik deze week vooral bezig geweest met het werkend krijgen van de database (dat was makkelijker gezegd dan gedaan).


**C - PROTOTYPEN EN UITWERKEN**

Om de API te kunnen verbinden met de mongoDB server hebben we een aantal gegevens nodig: een username, een daarbij passend wachtwoord en een link naar de database. Om vervolgens die gegevens uit de database te halen doe je hetzelfde als elke andere API: je maakt een variabele met als inhoud een query waar je waarden aan meegeeft om de database op te filteren. Dat ziet er bijvoorbeeld zo uit:
```javascript
const user = await userColl.findOne({username: username})
```
Op deze manier krijg je de resultaten van de query in een variabelen. In het geval van de inlog is dat één variabele, maar je kunt ook alle gebruikers opvragen en dan lokaal filteren, dit is niet handig omdat je dan meer tijd bent aan het ophalen van alle gegevens. Je hebt dat niet zo snel door als je een kleine database hebt, maar als ik ooit iets ga ontwerpen voor een grote database dan zijn dit soort dingen heel 
belangrijk.


**D - EVALUEREN**

Toen de login werkte met de gegevens uit de database heb ik aan mijn team tijdens de bespreking gevraagd of hun vonden dat het goed genoeg werkte en iedereen was er erg tevreden over. Ik heb de database niet meteen aan de praat gekregen, elke keer als het niet werkte copy paste ik de foutmelding in google en dan kon ik daar vaak wel verder mee anders ging ik vragen bij docenten en studenten


**E - SAMEN ONTWERPEN**

Er waren een hoop dingen die ik niet begreep aan mongoDB waar ik vragen over gesteld heb aan mijn docenten/medestudenten, ik had bijvoorbeeld eerst de verkeerde combinatie van gebruikersnaam en wachtwoord, omdat de database op Filip zijn account stond. Later gebruikte ik find in plaats van findOne, waardoor ik een array terugkreeg en de server had niet door dat het een array was, ik wilde uiteindelijk ook geen find maar findOne gebruiken.


## Week 5

**A - ORIËNTEREN EN BEGRIJPEN**

Deze week hadden we les over veiligheid en wat je allemaal wilt laten zien van gebruikers etc. Hierdoor kwam ik erachter dat er een probleem was bij het gebruik van onze gebruikersnaam en wachtwoord van mongoDB in het server.js bestand. Een mooie oplossing voor dat probleem is door DOTenv te gebruiken, dat is een pakketje op npm die je variabelen in een andere locatie opslaat, een .env bestand. Je kunt het .env bestand opslaan op een locatie in de server die niet publiek is en als je het bestand ook in je .gitignore zet kun je veilig gegevens die je niet openbaar wilt maken toch gebruiken in je code.

**B - VERBEELDEN EN CONCEPTUALISEREN**

Ik ben deze week begonnen met het ophalen van de gegevens uit de database, het belang van de gebruikers in deze situatie is natuurlijk het willen bekijken van gegevens. Als je naar een site gaat over muziek is het belangrijk dat je een overzicht kunt zien van nummers. Om dat te kunnen doen heb ik een aantal dingen nodig: een lijst met nummers in een database, een verbinding tussen de back-end en de database en een template in EJS waar ik alle informatie van de database naar door stuur om het mooi te presenteren voor de gebruiker. De inrichting van mijn gegevens in de database is als volgt: elk nummer heeft een titel, artiest, een album, een tempo(BPM), een key, een path naar de cover. vervolgens heb ik een verbinding met de database gemaakt met de volgende code:
```javascript
const uri = `mongodb+srv://${process.env.DB_USERNAME}:${process.env.DB_PASS}@${process.env.DB_HOST}/?retryWrites=true&w=majority&appName=techteam3`

const client = new MongoClient(uri, {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true,
  }
})

app.get('/', async (req,res) => {
  const db = client.db("muve")
  const songColl = db.collection("songs")
  const nummerLijst = await songColl.find().toArray()
  res.render('index', {songs})
}
```
Achteraf is het niet zo ingewikkeld, maar ik heb er heel lang over gedaan om de connectie met de database werkend te krijgen. De variabelen die ik uit de database krijg stop ik in een array met in elk array een object als nummer. Dat array stuur ik vervolgens door naar de 'index.ejs' waar ik de gegevens afgehandeld heb met de volgende code:

```ejs
<% for(var i=0; i<songs.length; i++) {%>
            <a href="/detail?id=<%= songs[i]._id %>">
                <div>
                    <img class="hoofdfoto" src="./images/covers/<%= songs[i].albumId %>.png"
                        alt="Achtergrondafbeelding">
                    <div>
                        <p><%= ((songs[i].likes.length/meesteLikes)*100).toFixed(0) %>%</p>
                    </div>
                </div>
                <div class="genres-flex-main">
                    <div class="titel-flex-main">
                        <div>
                            <h3><%= songs[i].title %></h3>
                            <p><%= songs[i].artist %></p>
                        </div>
                        <div>
                            <svg
                                src="./images/iconen/hart_filled.svg" alt="Like"
                                width="32px" height="32px" viewBox="0 0 24.00 24.00" fill="none"
                                xmlns="http://www.w3.org/2000/svg" stroke="#000000"
                                stroke-width="0.00024000000000000003">

                                <path
                                    d="M2 9.1371C2 14 6.01943 16.5914 8.96173 18.9109C10 19.7294 11 20.5 12 20.5C13 20.5 14 19.7294 15.0383 18.9109C17.9806 16.5914 22 14 22 9.1371C22 4.27416 16.4998 0.825464 12 5.50063C7.50016 0.825464 2 4.27416 2 9.1371Z"
                                    fill="none" />
                            </svg>
                        </div>
                    </div>
                    <div class="grid-mini">
                        <p><%= songs[i].genre %></p>
                        <p><%= songs[i].bpm %></p>
                        <p><%= songs[i].key %></p>
                    </div>
                </div>
            </a>
            <% } %>
```
Wat ik hier eigenlijk doe is voor elk object in de array een aantal sleutels laten zien, in dit geval de titel, artiest, genre, bpm, key en de afbeelding.

**C - PROTOTYPEN EN UITWERKEN**

Ik gebruik hier een for loop in plaats van forEach, omdat ik een spelfout had gemaakt waardoor ik dacht dat je geen forEach loops kunt gebruiken in EJS. Toen ik daar achter kwam vond ik het niet de moeite waard om deze loop te herschrijven naar een forEach loop. De reden dat ik liever forEach gebruik dan een for loop, is omdat een for loop variabelen gebruikt dat is op zichzelf prima maar wanneer je meerere loops binnen elkaar gebruikt kan dat onhandig worden.

**D - EVALUEREN**

Toen ik de functie werkend heb gekregen heb ik dat in de les aan mijn groepje laten zien, we hebben alle functionaliteit goed bekeken en we kwamen tot de conclusie dat dit lang niet genoeg is en dat we ook nog willen filteren. Daar ga ik volgende week mee aan de slag.

**E - SAMEN ONTWERPEN**

Op de vrijdag hebben we tijdens onze evaluatie ook naar het andere werk gekeken, ik was vooral bezig met de homepagina die Binc gemaakt had, omdat het voor mij belangrijk was om te weten welke informatie waar moest komen. We hebben gekozen voor twee verschillende manieren om het te laten zien en er was er al eentje klaar. Daar heb ik laten weten wat ik ervan vond en dat het misschien leuk was om een percentage van likes

## Week 6

**A - ORIËNTEREN EN BEGRIJPEN**
Ik ben deze week aan de slag gegaan met het filter

**B - VERBEELDEN EN CONCEPTUALISEREN**


**C - PROTOTYPEN EN UITWERKEN**


**D - EVALUEREN**


**E - SAMEN ONTWERPEN**


## Week 7

**A - ORIËNTEREN EN BEGRIJPEN**


**B - VERBEELDEN EN CONCEPTUALISEREN**


**C - PROTOTYPEN EN UITWERKEN**


**D - EVALUEREN**


**E - SAMEN ONTWERPEN**


## Week 8

**A - ORIËNTEREN EN BEGRIJPEN**


**B - VERBEELDEN EN CONCEPTUALISEREN**


**C - PROTOTYPEN EN UITWERKEN**


**D - EVALUEREN**


**E - SAMEN ONTWERPEN**


