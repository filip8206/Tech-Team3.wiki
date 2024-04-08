---
# Week van 12 februari

### WEEK 1 & 2

**Oriënteren en Begrijpen**  
In de eerste week heb ik mij vooral bezig gehouden met het begrijpen van de opdracht, het kiezen van een kant, en het creëren van een team.

**Verbeelden en Conceptualiseren, Samen Ontwerpen**  
Deze week zijn we begonnen aan de eerste schetsen van ons idee. Samen zijn we gaan zitten en hebben we de eerste ideeën geconceptualiseerd. Eerst bedachte we de functies die we wilden implementeren en vervolgens gingen we deze uitwerken op lofi niveau. Al snel kwamen we met een home- en detailpagina waarop je muziek kon filteren aan de hand van wat de gebruiker leuk vindt, deze kan liken en zo mensen kan ontdekken die dezelfde smaak hebben. Hiervoor maken we de volgende pagina’s: registreren en inloggen, browsen en filteren, matchen en chatten, aanpassen en personaliseren. Elke pagina heeft zijn eigen back- en frontend deel, en ik zal verantwoordelijk zijn voor het front-end gedeelte. We hebben een taakverdeling gemaakt om functies te verdelen, zodat iedereen zijn eigen deel had. Tjeerd werkt aan het inloggen, registreren en profiel voltooien, en ik werk aan de home-, match en chatpagina.


# Week van 26 februari

### WEEK 3

**Prototypen en Uitwerken**  
Deze week hebben we concreet gemaakt hoe onze stijl eruit zou gaan zien. Samen maakten we een Figma-project waarin we de basis van ons prototype vastlegde: kleuren, typografie, indeling, noem het maar op. 

**Samen Ontwerpen**  
Tegelijkertijd is Tjeerd gaan werken aan de inlog- en registreerpagina, zodat gebruikers een profiel kunnen aanmaken en personaliseren. Samen hebben we een hoofd stijlblad gemaakt om overkoepelende elementen vorm te geven, zoals typografie, kleuren en afstanden. Dit hebben we gedaan met variabelen, zodat we later in het project deze eenvoudig kunnen wijzigen en koppelen aan media queries, zoals het schermformaat en een darkmode.

**Evalueren**  
Samen met Tjeerd en het team, heb ik regelmatig om feedback gevraagd om de functies die ik heb ontworpen en gebouwd, zodat deze goed aansluiten aan de rest van de vormgeving én natuurlijk de backend kant. Ik wilde het zo goed mogelijk optimaliseren, zodat Filip en Lorenzo goed begrepen hoe ze de dynamische content moesten toepassen.

# Week van 4 maart

### WEEK 4

**Samen Ontwerpen**  
Deze week ben ik begonnen met de eerste interacties d.m.v. Javascript. Aangezien het skelet stond van de home- en detailpagina, kon ik verder aan de interacties, waaronder het filteren en sorteren. Samen met het team hebben we eerst besproken welke filters we willen toepassen, aangezien de gegevens in onze database moeten staan. We besloten om drie filter en vier stoer mogelijkheden toe te voegen.

**Prototypen en Uitwerken**  
Toen we de filters hadden vastgelegd, heb ik deze uitgewerkt tot een menu, zodat deze gekoppeld kon worden aan de database. Het menu heb ik met behulp van Javascript gemaakt, omdat deze alleen verschijnt wanneer je er op klikt.

```javascript
  toggleButton.addEventListener('click', function () {
    container.classList.toggle('list-view');
    updateButtonIcon();
    element.classList.toggle("grid1");
    element.classList.toggle("list1");
  });
```

# Week van 11 maart

### WEEK 5

**Prototypen en Uitwerken, Samen Ontwerpen**  
Deze week heb ik de filters volledige afgerond en samen met Lorenzo ervoor gezorgd dat deze werken en aanpassen op verschillende states. Zo moet er worden aangeven dat er filters zijn geselecteerd en welke en hoeveel dat er zijn. Dit heb ik aan de hand van Javascript gedaan, om bij te houden welke filters zijn toegepast.

Ook heb ik deze week een van mijn meest complexe container gemaakt. Deze container is dynamisch en bevindt zich in een grid. De container is vervolgens schaalbaar en veranderbaar van een grid- naar een list-view, wat ervoor zorgde dat ik veel flex-items in elkaar moest plaatsen. Maar het is gelukt, samen met het backend team, en daar ben ik trots op:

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
                            <svg id="<%= songs[i]._id %>" onclick="likeButton('<%= songs[i]._id %>')"
                                src="./images/iconen/hart_filled.svg" alt="Like"
                                class="<% for(var j=0; j<likes.length; j++) { if(likes[j] == songs[i]._id){ %>liked<% }} %>"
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

**Responsiveness**  
Ook heb ik deze week gewerkt aan responsiveness. De website is een mobile-first ontwerp, welke we óók wilden uitbreiden naar desktop - en alles daar tussenin - om het inclusiever te maken en meer gebruikers te trekken. Ik heb één kantelpunt toegevoegd: 800px, waarop een aantal elementen veranderen. Zoals de menubalk (van hamburger naar uitgeklapt), de padding en uitlijning van containers en de grootte van typografie en afbeeldingen. Zo zijn ze voor elk device geoptimaliseerd.

```css
@media screen and (max-width: 800px) {
    :root {
        --font-titel: 20px;
        --font-ondertitel: 18px;
        --container: 125px;
    }

    .normaal_menu {
        display: none;
    }
}
```

Verder ben ik meer details gaan toevoegen, zoals animaties. De animaties maken de gebruikerservaring beter en geven een soepeler gevoel. Zo heb ik diverse animaties toegevoegd bij het hoveren op, uitklappen van en klikken op elementen.

# Week van 18 maart

### WEEK 6

**Prototypen en Uitwerken, Samen Ontwerpen**  
Deze week heb ik nieuwe pagina’s gekoppeld en mij verdiept hoe ik deze werkend kan maken. Ik wilde een begin gaan maken op de match en profieldetail pagina’s. Deze pagina’s zijn qua layout hetzelfde als de home en nummerdetail pagina, alleen met andere content en een aantal kleine afwijkingen. De pagina’s heb ik dus gedeeltelijk overgenomen en aangepast waar nodig.

```css
app.get('/', async (req, res) => {
  res.render('index')
})
```

Verder heb ik kleine details aangepast, zoals het goed formatteren van teksten. Sommige teksten paste niet goed in bepaalde kaders, omdat het dynamische content is. Ik heb er voor gezorgd dat tekst zich dus aanpast aan het de container, en bijsnijdt indien nodig. Ook heb ik toegevoegd dat kleine letters automatisch worden omzet tot hoofdletters, om namen netjes weer te geven.

# Week van 25 maart

### WEEK 7

**Samen Ontwerpen**  
Deze week stond er veel op de planning. Ik begon met de like-button. Samen met Lorenzo keek ik naar de mogelijkheden om op te slaan wie welke nummers leuk vindt, om hun profiel erop af te stemmen. Wanneer iemand een nummer opslaat, moet dit natuurlijk worden gelogd, en er moet een visuele micro-interactie plaatsvinden. Lorenzo zorgde voor het backend gedeelte, en ik maakte de interactie plus de Javascript, aangezien de like animatie alleen moet afspelen wanneer je het nummer nog niet al leuk vond. Ook moest ik ervoor zorgen dat de primaire actie van de container (naar de detail pagina gaan) niet werd uitgevoerd wanneer je op de like knop klikt die ook in de container zit. Dit deed ik aan de hand van 'event.stopPropagation();'.

**Evalueren**  
De like animatie was lastiger dan ik dacht, aangezien ik een SVG wilde inkleuren, waar ik nog weinig verstand van had. Gelukkig heeft Danny mij goed geholpen en al mijn vragen beantwoord over SVG vullingen en strokes, waardoor ik een perfecte animatie kon maken. Ik vroeg het team om feedback, en paste deze indien mogelijk toe zodat de like knop perfect werkte.

```javascript
function likeButton(likeId) {
  const likeItem = document.getElementById(likeId);

  if (!likeItem.classList.contains('liked')) {
    likeItem.classList.add('liked');
    console.log("Like button werkt");

    event.stopPropagation();
    event.preventDefault();

    likeItem.classList.add("heartbeat");
    setTimeout(function () {
      likeItem.classList.remove("heartbeat");
    }, 1000);

    const url = 'http://localhost:9000/likePost';
```

**Prototypen en Uitwerken**  
Ook ben ik deze week begonnen met een nieuwe media query: darkmode. Aangezien ik eerder in dit project gebruik ben gaan maken van variabelen, kon ik deze eenvoudig implementeren. Ik vroeg aan het team welke kleuren combinaties zij het mooiste vonden, en implementeerde deze.

```css
@media (prefers-color-scheme: dark) {
    :root {
        --achtergrond-licht: var(--achtergrond-donker);
        --container-licht: var(--container-donker);
        --tekst-donker: var(--tekst-licht);
        --accent1: orange;
    }

    .titel-flex-main svg path,
    .titel-flex svg path {
        stroke-width: 1.5px;
        stroke: white;
    }
  }
```

# Week van 1 april

### WEEK 8

**Evalueren**  
Deze week draaide om de puntjes op de i. Samen met het team gingen we na wat er verder nog gedaan moest worden. Lorenzo maakte een to-do lijst met elementen die nog toegevoegd of gefixt moesten worden in de loop van de dagen. Ik nam een aantal taken op, en ging er direct mee aan de slag.

**Prototypen en Uitwerken, Samen Ontwerpen** 
Ik startte met het optimaliseren van de responsiveness bij de chatbox, stijlde ik foutmeldingen, maakte ik een 404-pagina en zorgde ik voor een volg-knop. Al deze taken namen best wat tijd in beslag, maar zorgde er wel voor dat het backend team verder kon werken aan deze functies nu ze in het document stonden en gestijld waren. Ook heb ik me verdiept in het maken van SVG animaties. D.m.v. de paths aan te padden met keyframes, kon ik gave microinteracties maken op bepaalde plekken, waaronder het logo:

```css
#logo path:nth-of-type(1) {
	fill: var(--accent1);
}

#logo path:nth-of-type(1) {
	animation: huppelen 2s ease-in-out;
}
```

Ook zorgde ik er samen met het backend team voor dat bepaalde pagina's persoonlijker werden. Met EJS code zorgde we hiervoor. In plaats van dat je gebruikersnaam op je profiel staat, staat er bijv. 'jou', en als nog niemand iets geliket heeft, staat er een melding dat dat zo is. Dit maakt het nét wat persoonlijker. 

```ejs
            <% if (eigenProfiel) { %>
            <h2>Nummers jij leuk vindt</h2>
            <% } else { %>
            <h2>Nummers die <%= user.name.split(" ")[0] %> leuk vindt</h2>
            <% } %>
```

Verder werkte ik de darkmode nóg verder uit, zodat elk icoontje en accentkleur zich aanpast op de gebruiker. 

Deze week heb ik veel met het team samen gezeten om feedback te verwerken, elkaar te helpen en de laatste bugs op te lossen. We evalueerde ons product en zorgde dat alles perfect werkte voor de eindoplevering.

# Reflectie

Ik vond dit een interessant project, en voornamelijk leuk omdat je je eigen kant mocht kiezen en echt in een team samenwerkte waarin iedereen deed waar diegene goed in was. Ik leerde veel nieuwe dingen, zoals EJS, GIT en Javascript functies. Ik vind het ontzettend gaaf wat we hebben gecreëerd met zijn vieren.

Het project was zelfs zo leuk, dat ik nog dagen zou kunnen doorwerken aan uitbreidingen van de huidige site. Denk aan meer afgestemde en dynamische content, meer persoonlijke touches geven en een betere versie van de chat. Verder zouden we nog gegevens kunnen importeren via API's, wat we nu niet hebben gedaan. 

Ik dacht eerst dat ik backend moest kiezen om meer kennis te vergaren voor de toekomst, maar uiteindelijk viel dat erg mee en heb ik best veel opgestoken van hun kant. Zeker niet alles, want ik heb zelf frontend gekozen, maar vond het interessant om samen te werken en te zien hoe we elkaar konden aanvullen.
