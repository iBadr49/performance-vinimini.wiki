## Analyseren

Bij deze opdracht heb ik de uitleg gelezen in de INSTRUCTIONS. <br>
De website die ik ga testen is [Play-In Utrecht](https://play-inutrecht.nl/?utm_source=GMBlisting&utm_medium=organic).

## Testen

Ik heb deze website getest via [PageSpeed Insights](https://pagespeed.web.dev/).<br>
De resultaten op mobile versie zijn te zien via deze [link](https://pagespeed.web.dev/analysis/https-play-inutrecht-nl/h9tdl8wyg4?form_factor=mobile).<br>
De resultaten op desktop versie zijn te zien via deze [link](https://pagespeed.web.dev/analysis/https-play-inutrecht-nl/h9tdl8wyg4?form_factor=desktop).

## Metrics

### LCP
LCP betekent Largest Contentful Paint. LCP rapporteert dus eigenlijk de weergavetijd van de grootste afbeelding of tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina geladen werd. <br>
Voor een goede gebruikerservaring hoort hier een inhoudsweergave van 2,5 seconden bij.<br>
Bij deze website is dat dus goed in orde.<br>
Stel je voor dat dit wel het geval was geweest, dan had je dit kunnen veranderen door het stylesheet aan te passen of door deze in de html toe te voegen. Hiermee zorg je ervoor dat je extra netwerkverzoeken vermijd.

### CLS
CLS betekent Cumulative Layout Shift. CLS is eigenlijk een indicator die meet/berekent hoeveel visuele stabiliteit er is op een webpagina tijdens het laden. <br>
De stabiliteit score moet tussen de 0 en de 0,1 zitten. Met stabiliteit wordt er bedoeld dat er geen beweging in de layout moet komen.<br>
De CLS voor deze website is 0. Dit is dus goed. <br>
Niet alle layout verschuivingen zijn slecht. Het kan ook zo zijn dat de gebruiker klikt op een knop en de knop verschuift een klein beetje. Zolang de verschuiving maar dicht genoeg bij de interactie plaatsvindt dat de relatie duidelijk is voor de gebruiker.<br>
Wat je aan een ongewenste verschuiving kan doen is checken of afbeeldingen wel een afmeting hebben of css transform gebruiken, in plaats van height en width. Hiermee zou je wat kunnen oplossen.

### FCP
FCP betekent First Contentful Paint. FCP meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven.<br>
De FCP van deze website is 1,7. FCP kan tussen de 0 en de 1,8 zitten. Dat zit hier dus goed. <br>
om deze score te verbeteren zou je de prestatie audit van Lighthouse kunnen uitvoeren en hier vervolgens aan werken.

### SI
SI betekent Speed Index. Dit is een meetinstrument voor een website. Het bepaalt de laadtijd van zichtbare delen op de pagina. Deze kan je bijvoorbeeld ook zien in Lighthouse. Speed index is belangrijk bij de SEO samen met de TTI en FCP. Hiermee kan je de website optimaliseren.<br>
De SI van de website is 2,3. Dit is dus niet optimaal. Dit zouden we kunnen verbeteren door niet gebruikte Javascript te verwijderen.

### TBT
TBT betekent Total Blocking Time. Dit is een meetmethode voor het laden van een pagina. Het meet hoelang het duurt voordat er voorbij een blokkade is.<br> De TBT van deze website is 200 ms. Dit mag tussen de 0 ms en 200 ms zitten. Deze website zit dus op het randje. <br>
Wat ze hieraan kunnen doen is ongebruikte Javascript code verwijderen, een Lighthouse test doen of de code herstructueren.

## Test resultaat
![Schermafbeelding 2023-04-20 204753](https://user-images.githubusercontent.com/112856683/233459962-7ecd2dff-5037-42dd-945b-4d6be70a1f77.png)


