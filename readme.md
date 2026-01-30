# Karaoke radje
Hi schatjes,
Dit karaoke radje is helemaal voor jullie dus doe er vooral mee wat je wil, maar om niet heel de code te breken heb ik toch even een kleine uitleg.

## Installeren
Je moet [Visual Studio Code] (https://code.visualstudio.com/) even downloaden, dit is gratis. 
Als je dit hebt gedaan, dan moet je een account maken en de live server plugin installeren. Plugins installeren doe je bij de balk aan de rechterkant bij het icoontje met de vier blokjes. Hier kun je live server intikken en deze moet je even downloaden.

## Voordat je code gaat aanpassen:
Voordat jullie aan de slag gaan met het aanpassen van dingen wil ik graag het volgende delen:
* Hoofdletters en kleine letters maken uit! Mocht je per ongeluk een categorie hebben aangepast met een hoofdletter terwijl dit zonder had gemoeten, dan werkt het dus niet meer
* Elke bracket dit je opent moet je ook weer sluiten. Wanneer je dit niet doet werkt dus ook niets meer.
* Wanneer je klaar bent met je code zie je als het goed is rechtsonder in de zwarte balk de test 'go live' staan. Wanneer je hierop drukt zorgt de live server extensie die je hebt gedownload ervoor dat je op een lokale webpagina komt waarin je kunt zien wat je hebt gemaakt en het dus ook kunt testen. Let op: Dit is een lokale webpagina, anderen kunnen dit dus niet opzoeken.
* Wanneer je notities wilt toevoegen (bijvoorbeeld welk nummer het is etc) kun je comments toevoegen. In het bovenste gedeelte (de html) kun je dit doen door <!-- en hierin je boodschap toe te voegen, vervolgens sluit je het als volgt af: -->
In de javascript code kun je dit doen met een dubbele slash, dit geeft je een comment van een regel, deze hoef je niet af te sluiten (maar zorg er dus wel voor dat je comment na je code, anders wordt je code ook een comment en werkt het dus niet)

## Styling aanpassen
Mocht je iets aan de styling kunnen aanpassen, dan kan dit in het style.css bestand
```javascript
    text{
        font-family:Helvetica, Arial, sans-serif;
        font-size:25px; 
        pointer-events:none;
    }
```
```javascript
    <div id="chart"></div>
    <div id="videos"><h1></h1></div>
    
    <script src="https://d3js.org/d3.v3.min.js" charset="utf-8"></script>
    <script type="text/javascript" charset="utf-8">
        var padding = {top:20, right:40, bottom:0, left:0},
            w = 500 - padding.left - padding.right,
            h = 500 - padding.top  - padding.bottom,
            r = Math.min(w, h)/2,
            rotation = 0,
            oldrotation = 0,
            picked = 100000,
            oldpick = [],
            color = d3.scale.category20();
```
In deze pagina kun je de styling aanpassen. Wanneer je iets wil aanpassen graag niet aan de positionering zitten want anders stort het hele gebeuren in (dus padding, weight, position, margin en left)
Wat je wel kunt doen:
* font-family aanpassen --> Dit verandert het lettertype van het project
* font-size aanpassen --> Dit verandert de grootte van het lettertype
* font-weight: bold toevoegen --> Dit maakt het lettertype dikgedrukt
* color = .... aanpassen, --> dit verandert de kleur van de vlakken op het radje. Je kunt ook zelf kleuren uitzoeken maar een kleurschema geeft je verschillende kleuren die bij elkaar passen. Wanneer je dit wil doen dan moet je even kijken op [deze site] (https://d3js.org/d3-scale-chromatic/categorical) en dan geeft deze je de code om dit aan te passen. 

## Categorieën aanpassen
Om categorieën toe te voegen, kun je telkens hetzelfde blokje code gebruiken en onder de bestaande code plakken. Je kunt zo veel categorieën toevoegen als je wil en hier zit niet echt een limiet aan. Je hoeft ook niet aan te geven hoe veel categorieën of liedjes binnen een categorie je precies hebt, dit voegt hij automatisch toe (dus blijf vooral van de code onder dit af xoxo)
```javascript
var data = [
     {
         "label":"Oldies",
         "value":1,
         "videos":[
                "https://www.youtube.com/watch?v=MOEOT4EvfLo", // Have you ever seen the rain - Creedence clearwater revival
                 "https://www.youtube.com/watch?v=SfIj1GMU45Q&t=3s", // Vienna - Billy Joel
                 "https://www.youtube.com/watch?v=GH5Brf0JPtA" // Don't look back in anger - Oasis
                ]
     },
     {
         "label":"1970",
         "value":1,
         "videos":[
                 "https://www.youtube.com/watch?v=WHayJZ3eMcE&list=PL8D4Iby0Bmm9YIOqqHPRWWIL3Eb7GR2pq&index=2", // Dancing queen - ABBA
                 "https://www.youtube.com/watch?v=jF4xOhCdrlo&list=PL8D4Iby0Bmm9YIOqqHPRWWIL3Eb7GR2pq&index=3", // Hopelessly Devoted to you - Olivia newton john
                 "https://www.youtube.com/watch?v=7aNW9hRKYA8&list=PL8D4Iby0Bmm9YIOqqHPRWWIL3Eb7GR2pq&index=4" // Take me home, country roads - John Denver
                 ]
    }]
```
Je kunt categorieën als volgt toevoegen:
Achter label kun je de naam van de categorie ingeven, dit is de categorie die dus op het radje komt te staan.
Achter videos, na de nietjes kun je tussen dubbele aanhalingstekens een youtube-link plakken van het liedje wat je wil gebruiken.De link sluit je ook af met dubbele aanhalingstekens en een komma wanneer je nog een liedje in de categorie wil stoppen. Het laatste liedje uit een categorie sluit je dus niet af met ook komma!
Als je erbij wil zetten welke liedjes je gebruikt, dan kun je deze erbij commenten. Dit doe je door de dubbele slash en dan erachter te zetten welk liedje je gebruikt. Doe dit wel NA de code die je hebt neergezet, anders wordt je code ook weg gecomment :)