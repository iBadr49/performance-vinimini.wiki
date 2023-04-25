# Performance Audit | 17-04
Ik heb [AirArabia](https://www.airarabia.com/en) gekozen en om deze website te gaan testen, dit komt omdat ik vaak via deze website mijn vluchten boek, en een slechte ervaring op heb gehad, vooral het laden van de vluchten, gegevens etc alles duurt soms heel lang om te laden en dat is vervelend.

Ik heb PageSpeed Insights gebruikt en een performance test gedaan van AirArabia, [Mobile](https://pagespeed.web.dev/analysis/https-www-airarabia-com-en/zhi6h3cjlv?form_factor=mobile) | [Desktop](https://pagespeed.web.dev/analysis/https-www-airarabia-com-en/zhi6h3cjlv?form_factor=desktop). En hieruit blijkt dat de performance niet goed is.

## Largest Contentful Paint | LCP
LCP meet de snelheid van het laden van een webpagina en geeft aan wanneer het grootste zichtbare content element wordt geladen voor de gebruiker, zoals een afbeelding, video of knop.

Deze site heet een LCP score van 3,8s, tussen de 2,5s en 4s is niet een slechte score maar kan het moet worden verbeterd.
Het blijkt dat er ongebruikt javascript wordt geladen en dat is een van de reden waarom de score laag is. Als we dat gaan verwijderen dan gaat de score omhoog met 2.7s

## First Contentful Paint | FCP
FCP staat voor de tijd die het kost voordat de eerste inhoud (tekst, afbeeldingen, video's, etc.) op een webpagina wordt weergegeven voor de gebruiker. Het is een belangrijke indicator voor de laadtijd van een webpagina. Een snellere FCP zorgt voor een betere gebruiker ervaring omdat de gebruiker sneller kan beginnen met het bekijken van de inhoud van de pagina.

## Cumulative Layout Shift | CLS
CLS staat voor de stabiliteit van een webpagina tijdens het laden. Het meet de visuele stabiliteit van elementen op de pagina terwijl deze worden geladen en geven een score op basis van hoeveel de elementen veerschuiven tijden het laden. hoe lager het score is hoe beter de gebruikers ervaring is,  omdat er minder onverwachte veranderingen optreden tijdens het bekijken van de pagina.

Deze site krijgt een CLS score van 0,89 en dat is niet goed, het moet onder de 0,1s zijn. Dat komt door de afbeelding elementen, ze hebben geen expliciete width en height, er wordt ook veel gebruikt van animaties die niet samengesteld, en dat kan leiden dat de CLS toeneemt. Als we dit gaan verbeteren dan kan het zijn dat de score onder de 0,1 wordt.

## Speed Index | SI
SI is een meetinstrument voor de laadtijd van een webpagina en geeft aan hoe snel de inhoud van een pagina visueel wordt weergegeven voor een gebruiker. Het meet de snelheid waarmee de inhoud van een pagina verschijnt en geeft een score op basis van hoe snel deze zichtbaar wordt voor de gebruiker. Hoe lager de score, hoe beter gebruikerservaring, omdat de pagina sneller wordt geladen en de gebruiker minder lang hoeft te wachten.

De SI van deze website is 8,5s dat betekent dat de site in totaal 8,5s doet om volledig te laden.  En dat is wel een slechte score, om dit te kunnen verbeteren en de site versnellen moeten we de anderen metrics (bovenstaande) fixen.

## Total Blocking Time | TBT
TBT meet de tijd die een webpagina nodig heeft om te reageren op interacties van gebruikers. Het meet de totale tijd waarin de hoofd thread van de pagina is geblokkeerd en geen interactie mogelijk is. Een lagere TBT geeft dat de pagina sneller reageert op interacties en biedt daardoor een betere gebruikers ervaring.
