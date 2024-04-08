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

Op de vrijdag hebben we tijdens onze evaluatie ook naar het andere werk gekeken, ik was vooral bezig met de homepagina die Binc gemaakt had, omdat het voor mij belangrijk was om te weten welke informatie waar moest komen. We hebben gekozen voor twee verschillende manieren om het te laten zien en er was er al eentje klaar. Daar heb ik laten weten wat ik ervan vond en dat het misschien leuk was om een percentage van likes te laten zien.

## Week 6

**A, B & C**
Als je als gebruiker een specifiek nummer zoekt, of een bepaalde voorkeur hebt voor nummers is het handig als je het overzicht van nummers kunt filteren. Hierom hebben we besloten dat we een filter in de website willen maken waardoor je het overzicht van nummers wat specifieker kunt maken als je iets zoekt. Ook is het handig als je je pagina wilt delen of opslaan dat je filterinstellingen blijven staan, hierom zet ik de instellingen in de URL, dat is nodig omdat je anders buiten de scope van je GET of POST request gaat. Je zou ook de variabelen van het filter buiten de scope kunnen halen en lokaal op de server kunnen opslaan of in cookies, maar dan kun je niet een gefilterde pagina delen. voor deze functionaliteit heb ik een aantal dingen nodig:

1. Het filter formulier uit de EJS moet een POST request sturen die ik vervolgens ontvang op de server
2. Het in het POST request moet ik alle filterinstellingen omzetten naar een URL die terug te lezen is bij het GET request
3. De URL moet worden omgezet naar variabelen in de GET request
4. Er moet een if-statement komen voor als je wel of geen filter gebruikt
5. De gegevens worden gefilterd en gesorteerd en op dezelfde manier als eerst getoond

Ik heb dat met de volgende code gedaan:
```javascript
app.get('/', async (req,res) => {
  const db = client.db("muve")
  const songColl = db.collection("songs")

  //nummers ophalen + pagina renderen
  if(Object.keys(req.query).length > 0){
    const {sorteren} = req.query
    const key = req.query.key.split(",")
    const genre = req.query.genre.split(",")
    let bpm = req.query.bpm.split(",")
    bpm = [parseInt(bpm[0]), parseInt(bpm[1])]
    console.log(key, genre, sorteren, bpm)

    let songs = await songColl.find({
      "bpm": { $gte: bpm[0], $lte: bpm[1] },
      "genre": { $in: Array.isArray(genre) ? genre : [genre] },
      "key": { $in: Array.isArray(key) ? key : [key] }
    }).sort({[sorteren]: -1}).toArray()
    res.render('index', {songs})
  }else{
    let songs = await songColl.find({}).toArray()
    res.render('index', {songs})
  }
```

Ik heb een aantal problemen moeten oplossen om dit zover te krijgen, als eerste komen arrays als strings uit de URL, hierdoor moet je de strings weer terug omzetten, dat doe je met de .split() functie, je geeft daar een waarde mee waar allee gegevens mee worden gescheiden in mijn geval een "," en dan geeft die functie een mooi array terug. Als tweede alle type variabelen die je meegeeft in een URL komen er als strings uit, maar ik wil niet altijd een string gebruiken bijvoorbeeld bij het BPM. Om dit op te lossen maak ik van de array met BPM een array met BPM als integer door de parseInt() functie te gebruiken, die zet elke variabele om naar een integer. Vervolgens heb ik een if statement gemaakt waarin ik kijk of er gegevens zijn meegegeven in de URL, want dat is natuurlijk niet altijd het geval. En daarna stuur ik de gegevens die uit de database terugkomen mee naar de index.ejs pagina.

**D - EVALUEREN**

Zelf heb ik tijdens het coderen constant nagedacht of er uitzonderingen zijn waar ik rekening mee moet houden, wat als bijvoorbeeld iemand filtert op alleen BPM en diegene wilt alle key's zien, dat kan dan niet omdat je filtert op een key die leeg is. Hiervoor heb ik bij het POST request veel if statements gemaakt voor als een variabele leeg is hoe die dan opgevuld moet worden.
```javascript
if(key === undefined){key=["a", "b", "c", "d", "e", "f", "g"]}
```

**E - SAMEN ONTWERPEN**

Op de vrijdag hebben we weer een soort kort overleg gehouden om te kijken wie wat gedaan heeft, ik heb het hele team met het prototype laten spelen om te kijken of ze het goed genoeg vonden. Iedereen vond eigenlijk wel dat het prototype aan de eisen voor het filteren voldoet dus dat was voor mij een makkelijke feedback. Ik heb ook in deze week geleerd hoe ik moest communiceren met chatGPT. Het is namelijk heel lastig om op de site van mongoDB te vinden hoe je een query schrijft voor het idee dat ik heb, maar mongoDB kan je daar heel makkelijk antwoord op geven. Om ervoor te zorgen dat ik wel begrijp wat ik codeer zorg ik dat ik altijd in mijn vraag naar chatGPT andere namen voor variabelen gebruik als de variabelen die ik daadwerkelijk in mijn code heb, waardoor ik zie wat met welke variabele gebeurt.

## Week 7

**A, B & C**

Voor deze week heb ik een flinke taak op me genomen, ik wil het mogelijk maken voor gebruikers om te chatten. Ik heb er lang over nagedacht en ben tot de conclusie gekomen dat ik twee opties heb: als eerste kon ik voor elke chat een cluster aanmaken, op deze manier kun je je chats duidelijk binnen een cluster laten zien. Ik heb echter gekozen om voor alle chats samen één cluster te gebruiken, op deze manier houd ik de database overzichtelijk door niet te veel clusters te maken. Ook is het op die manier heel lastig om erachter te komen tussen welke accounts de chats zijn en moet je alle clusters door gaan in plaats van alle items in een cluster. Een ander voordeel is dat ik niet een heel cluster hoef op te vragen van MongoDB, maar dat ik een array krijg met objecten erin, elk object is een bericht en bevat metadata over welke gebruiker het bericht gestuurd heeft.

Er zijn een aantal dingen nodig voor een werkende chat: 
1. Een pagina die je chat laat zien
2. Een formulier met een chatbox en verzend knop
3. Een POST request waarin je de chat naar de database stuurt om op te slaan
4. Een GET request waar ik de chatgegevens ophaal en doorstuur naar de EJS pagina

Ik heb dat als volgt uitgewerkt in de server.js:
```javascript
app.get('/chat', async (req,res) => {
    const db = client.db("muve")
    const chatColl = db.collection("chats")
    const userColl = db.collection("users")

    // chatbox gegevens ophalen
    let chats
    if(Object.keys(req.query).length > 0){
      chats = await chatColl.findOne({$and: [
        {users: userID},
        {users: req.query.chatID}
      ]})
      chats.users.forEach((otherUser) => {if(otherUser != req.session.userID){req.session.chatID = otherUser}})
      req.session.chatID = req.query.chatID
    } else {
      if(chats != null ){
        chats = await chatColl.findOne({users: userID})
        chats.users.forEach((otherUser) => {if(otherUser != req.session.userID){
          req.session.chatID = otherUser
          res.redirect(`/chat?chatID=${otherUser}`)
        }})
      }
    }

    //als je geen chats hebt meteen pagina renderen
    if(!chats){res.render(`chat`, {chats, userID})}
    else{
      let volgorde = ["receive", "send"]
      req.session.echteChatID = chats._id
      if(chats.users[0] === userID){
        volgorde.reverse()
        req.session.chatUser = 0
      } else {req.session.chatUser = 1}

      // chat overzicht gegevens ophalen
      const chatOverzicht = await chatColl.find({users: userID}).toArray()
      let andereGebruikers = []
      chatOverzicht.forEach((chat) => {
        chat.users.forEach((user) => {if(user != userID){
          let zetErin = new ObjectId(user)
          andereGebruikers.push(zetErin)
        }})
      })
      const overzichtGegevens = await userColl.find({_id: { $in: Array.isArray(andereGebruikers) ? andereGebruikers : [genandereGebruikersre] }}).toArray()

      res.render('chat', {chats, volgorde, overzichtGegevens, userID})
    }
  }
  req.session.backURL = req.url
})

app.post('/sendChat', async (req,res) => {
  const db = client.db("muve")
  const coll = db.collection("chats")
  const sendChat = {user: req.session.chatUser, text: req.body.chat}
  await coll.updateOne({_id: new ObjectId(req.session.echteChatID)}, {$push: {chat: sendChat}})
  res.redirect(`/chat?chatID=${req.session.chatID}`)
})
```
Ik kijk in de URL welke chat een gebruiker heeft geselecteerd, de vormgeving is namelijk zo gemaakt dat we op een pagina een chat selecteren en laten zien. Dat maakt het voor mij meer een uitdaging dan als we dat los zouden doen. Wanneer de gebruiker geen chat id in de URL heeft laat ik gewoon de eerste chat in de database zien, anders zoek ik de chat waar de gebruiker deel aan neemt en de gebruiker uit de URL aan deelnemen. Vervolgens kijk ik welke chat van de ingelogde gebruiker gebruiker is, want die laat ik natuurlijk aan de rechter kant van het scherm zien, om dit te doen geef ik een array mee die de juiste naam voor in de class op de front-end bevat waardoor dat werkt. Ook sla ik het id van de chat op in session storage, zodat je je chat in de juiste chat verstuurt als je er meerdere hebt. Daarna maak ik een array met alle gebruikers waar je een chat mee hebt en dan ga ik voor elke gebruiker wat gegevens ophalen zoals naam en foto om die te laten zien in het overzicht aan de linker kant van het scherm.


Ook heb ik in dezelfde week een systeem gemaakt waarin een gebruiker nummers kan liken, dat is natuurlijk handig voor de gebruiker omdat die dan kan zien welke nummers die zelf leuk vind en van andere gebruikers kan zien wat voor muzieksmaak die heeft en of hij diegene wilt volgen. Voor een like systeem moeten een aantal dingen gebeuren:

1. De database moet voor elk nummer een sleutel hebben met alle gebruikers die het nummer liken, en andersom hebben gebruikers een sleutel nodig met een array met alle nummers die ze geliked hebben
2. Elke like knop moet aan de database doorgeven dat je een nummer toevoegd aan je likes
3. Wanneer je iets wilt un-liken moet je dat ook aan de database doorgeven
4. gelikete nummers moeten worden opgehaald en op behoorlijk wat pagina's worden laten zien

Ik heb dat opgelost met de volgende code:
```javascript
// een post liken
app.post('/likePost', async (req, res) => {
  const songID = req.body.songID
  const userID = req.session.userID
  const db = client.db("muve")
  const coll = db.collection("users")
  const songColl = db.collection("songs")

  //like aan de user db toevoegen
  await coll.updateOne({_id: new ObjectId(userID)}, { $push: {likes: songID}})

  //like aan de nummer db toevoegen
  await songColl.updateOne({_id: new ObjectId(songID)}, { $push: {likes: userID}})
})

// een post unliken
app.post('/unlikePost', async (req, res) => {
  const songID = req.body.songID
  const userID = req.session.userID
  const db = client.db("muve")
  const coll = db.collection("users")
  const songColl = db.collection("songs")

  //like van de user db verweideren
  await coll.updateOne({_id: new ObjectId(userID)}, { $pull: {likes: songID}})

  //like van de nummer db verweideren
  await songColl.updateOne({_id: new ObjectId(songID)}, { $pull: {likes: userID}})
})
```
Ik maak gebruik van een functie in javascript gekoppeld aan het EJS bestand waardoor ik een POST request stuur met daarin het ID van de gebruiker dat ziet er als volgt uit:
```javascript
function likeButton(likeId) {
  const likeItem = document.getElementById(likeId);

  // Controleer of de class "liked" nog niet is toegevoegd aan likeItem
  if (!likeItem.classList.contains('liked')) {
    likeItem.classList.add('liked');
    console.log("Like button werkt");

    event.stopPropagation();
    event.preventDefault();

    // URL waar de POST-request naartoe wordt gestuurd
    const url = 'http://localhost:9000/likePost';

    // De gegevens die je wilt verzenden (in JSON-formaat)
    const data = {
      songID: likeId
    };

    // Instellingen voor het POST-verzoek
    const requestOptions = {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(data)
    };

    const likeCount = document.getElementById('songLikeCount');
    if (likeCount) {
    let likeCountValue = Number(likeCount.innerText);

    likeCountValue ++
    likeCount.innerHTML = (likeCountValue).toString();
    console.log(likeCountValue);
    }

    // Stuur het POST-verzoek met behulp van fetch
    fetch(url, requestOptions)
      .then(response => {
        if (!response.ok) {
          throw new Error('Netwerkrespons was niet ok');
        }
        return response.text(); // Lees de JSON van de respons
      })
      .then(data => {
        console.log('Response ontvangen:', data);
        // Hier kun je de ontvangen gegevens verwerken
      })
      .catch(error => {
        console.error('Er is een fout opgetreden:', error);
      });
  } 
  
  
  else {
    likeItem.classList.remove('liked');
    console.log("Unlike button werkt");

    event.stopPropagation();
    event.preventDefault();

    likeItem.classList.add("heartbeat-remove");
    setTimeout(function () {
      likeItem.classList.remove("heartbeat-remove");
    }, 1000);

    // URL waar de POST-request naartoe wordt gestuurd
    const url = 'http://localhost:9000/unlikePost';

    // De gegevens die je wilt verzenden (in JSON-formaat)
    const data = {
      songID: likeId
    };

    // Instellingen voor het POST-verzoek
    const requestOptions = {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(data)
    };

    const likeCount = document.getElementById('songLikeCount');
    if (likeCount) {
    let likeCountValue = Number(likeCount.innerText);

    likeCountValue -- 
    likeCount.innerHTML = likeCountValue
    console.log(likeCountValue)
    }

    // Stuur het POST-verzoek met behulp van fetch
    fetch(url, requestOptions)
      .then(response => {
        if (!response.ok) {
          throw new Error('Netwerkrespons was niet ok');
        }
        return response.text(); // Lees de JSON van de respons
      })
      .then(data => {
        console.log('unliked');
        // Hier kun je de ontvangen gegevens verwerken
      })
      .catch(error => {
        console.error('Er is een fout opgetreden:', error);
      });
  }
}
```
Wanneer ik het id van de like heb ontvangen in het POST request zet ik het id van het nummer in de lijst van gelikete nummers en zet ik het id van de gebruiker in de lijst van geliket door welk account van het nummer. Dit is nu extra werk, maar dat maakt het makkelijker om later de likes op te halen. Als je bij iemands account likes wilt laten zien kun je heel makkelijk een array opvragen en dan elk item uit de array terug halen uit de database van nummers waardoor je de nummers kunt laten zien. Dat heb ik bijvoorbeeld gedaan op de detailpagina van profielen:
```javascript
app.get('/matchprofiel', async (req,res) => {
    let matchID = req.query.id
    const db = client.db("muve")
    const userColl = db.collection("users")
    const songColl = db.collection("songs")
    const volgers = await userColl.findOne({_id: new ObjectId(req.session.userID)})
    const user = await userColl.findOne({_id: new ObjectId(matchID)})
    const userID = req.session.userID
    let likes
    if(user.likes.length > 0){
      const likeID = user.likes.map(id => new ObjectId(id))
      likes = await songColl.find({_id: { $in: likeID}}).toArray()
    }
    if (matchID == req.session.userID) {
      const eigenProfiel = true
      res.render('matchprofiel', {user, likes, volgers, backButtonURL, eigenProfiel, userID})
    } else {
      const eigenProfiel = false
      res.render('matchprofiel', {user, likes, volgers, backButtonURL, eigenProfiel, userID})
    }
})
```


**D - EVALUEREN**

Ik was deze week vooral veel zelf aan het evalueren tijdens het coderen. Ik ging gewoon aan de slag met een taak en elke keer testen als ik iets had dat werkte. Wanneer ik aan het testen was ging ik zoeken naar uitzonderingen die je als bij een gebruiker kunnen voorkomen, bijvoorbeeld het un-liken van een nummer, ik had daar nooit over nagedacht totdat ik eenmaal bezig was. Het is voor mij dus erg handig om al werkend constant te testen of het werkt en of ik bugs kan vinden die ik eruit kan halen. Ook heb ik natuurlijk vrijdag tijdens de evaluatie met het team gekeken naar mijn functies om te kijken of hun het goed vonden werken.

**E - SAMEN ONTWERPEN**
Ik heb deze week enorm veel samengewerkt met Binc (front-end), om het liken en un-liken goed te krijgen, hij had namelijk mooie animaties gemaakt, maar daarvoor was het nodig dat een class van een image veranderde. Ik heb Binc daarbij geholpen door voor hem in EJS de classes toe te voegen wanneer nummers geliked zijn en niet. Ook heb ik natuurlijk Filip geholpen met vragen die hij had over de code die hij aan het maken was. Ik heb meer kennis over node.js dan Filip, waardoor ik hem soms makkelijk kon helpen met een probleem waar hij tegenaan liep.


## Week 8

**A, B & C**

Deze week was erg warrig, ik heb geen overzicht bijgehouden van wat ik precies gedaan heb dus ik laat wat korte dingen zien.

De profielpagina van jezelf en van iemand anders waren eerst verschillende URL's, maar dat is niet nodig is. Om dat op te lossen heb ik gecheckt of er een id in de URL zit, wanneer dat niet zo is word de ingelogde gebruiker automatisch laten zien.
```javascript
let matchID = req.query.id
    if(req.query.id){matchID = req.query.id}
    else{matchID = req.session.userID}
```

Ik heb nog een volg functie toegevoegd, wat eigenlijk hetzelfde is als het liken maar dan met andere namen voor de variabelen. Ook heb ik het zo gemaakt dat je alleen kunt chatten met mensen die je volgt, wanneer je iemand ontvolgt word de chat dan ook automatisch verwijderd, die code ziet er als volgt uit:
```javascript
// een match volgen
app.post('/followUser', async (req,res) => {
  const followUser = req.body.userID
  const db = client.db("muve")
  const coll = db.collection("users")
  const chatColl = db.collection("chats")

  //toevoegen bij following
  await coll.updateOne({_id: new ObjectId(followUser)}, { $push: {followers: req.session.userID}})

  //toevoegen bij followers
  await coll.updateOne({_id: new ObjectId(req.session.userID)}, { $push: {following: followUser}})

  const chat = await coll.findOne({_id: new ObjectId(followUser)})

  if(chat.following){
    chat.following.forEach((follower) => {
      if(follower === req.session.userID){
        chatColl.insertOne({
          users: [req.session.userID, followUser],
          chat: []
        })
        console.log("de users volgen elkaar, er wordt een chat aangemaakt")
      }
    })
  }
})

// een match ontvolgen
app.post('/unfollowUser', async (req,res) => {
  const followUser = req.body.userID
  const db = client.db("muve")
  const coll = db.collection("users")
  const chatColl = db.collection("chats")

  const chat = await coll.findOne({_id: new ObjectId(followUser)})

  if(chat.following){
    chat.following.forEach((follower) => {
      if(follower === req.session.userID){
        chatColl.deleteOne({
          $and: [
            { users: req.session.userID },
            { users: followUser }
          ]
        })
        console.log("de users volgen elkaar niet meer, de chat wordt verweiderd")
      }
    })
  }
```

Er zijn nog allemaal kleine patches die ik gedaan heb maar dit zijn mijn highlights. Je kunt al mijn werk zien in gitHub.

**D - EVALUEREN**

Deze week heb ik het hele prototype meerdere keren doorgenomen om zo veel mogelijk bugs eruit te halen, dat heeft het hele team gedaan. Verder heb ik ook mijn vader het prototype door laten nemen om te kijken of hij toevallig iets kon vinden wat niet werkte. Dat heeft hij gelukkig niet kunnen vinden.

**E - SAMEN ONTWERPEN**

Ik heb in de laatste week het meeste samengewerkt, ik heb veel gezocht naar fouten in de website of dingen die we beter anders kunnen maken. Ik heb veel feedback gegeven aan mijn teamgenoten en ik heb heel kritisch gekeken naar iedereen zijn werk. Hierdoor werkte we enorm veel samen, er werd constant in de groepsapp gepraat over wat gedaan moest worden. Ik had bedacht om een lijstje te gaan bijhouden met alle punten die verbeterd moesten worden en daar hebben we op dinsdag in de les een taakverdeling over gemaakt. Iedereen heeft netjes alles opgelost en is blijven zoeken naar meer verbeterpunten totdat de deadline kwam en daar hebben we alles ingeleverd.
