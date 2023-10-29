In deze sprint word er meer gesproken over accessibility. Wat hou dat eigenlijk in? In deze sprint word er meer verdiept in de toegankelijkheid. Mensen gebruiken het internet op andere manieren. Mensen die blind of slechtziend zijn hebben moeite met lezen, hoe ga je hiermee om wanneer je een website opbouwd? In deze analyse word er onder andere gekeken naar feedback die in de vorige [sprint](https://github.com/SamaraFellaDina/the-client-website/wiki) is besproken. En wat voor feedback hebben de andere groepen gekregen? Kan ik daar ook rekening mee houden? 


# Wat was de feedback van de vorige sprint?
Op 12 oktober 2023 hebben we onze sprint review gehouden bij het Funda hoofdkantoor. Tijdens deze review hebben we onze user stories, presentatie en website getoond en waardevolle feedback ontvangen. Enkele belangrijke punten die naar voren kwamen, zijn:

* **Pagina-titel**: Het voorstel is om de pagina de naam "Bewaarde huizen" te geven, wat de meest prominente titel van de website zou moeten zijn, met gebruik van `h1` of `h2`, in plaats van "Mijn Lijsten".
* **Navigatie**: Er is discussie geweest over de locatie van de navigatie, waarbij werd gesuggereerd om deze aan één kant te plaatsen, ofwel links of rechts, maar niet aan beide zijden.
* **Iconen voor "Mijn Huis" en "Profiel"**: Er werd voorgesteld om pictogrammen toe te voegen voor "Mijn Huis" en "Profiel" en deze naast de bestaande 3-balk navigatielijst te plaatsen.
* **Notificaties**: Het idee van notificaties werd besproken, met name voor gebeurtenissen zoals het maken van huizen, het bereiken van de lijstlimiet en het verwijderen van huizen. Dit zou de gebruikerservaring kunnen verbeteren.
* **Een maximaal aantal lijsten aanmaken**: Er werd ook aan ons voorgesteld om goed na te denken over hoeveel huizen er per persoon aangemaakt kan worden. we moesten ons daarbij voorstellen dat stel iemand 100 lijsten aanmaakt dat dat heel zwaar en duur kan zijn voor de database.
* **Breadcrums**: in principe hebben we heel goed aangegeven op welke pagina de gebruiker is als je op de "bewaarde huizen" pagina zijn. Alleen wat nog niet duidelijk te zien is , is hoe de gebruiker daar is gekomen dat moeten we meer laten zien.
* **Lijsten verwijderen**: we hebben nog geen functie bedacht en gebouwd waarbij als mensen klaar zijn met hun laast hoe ze die dan kunnen verwijderen. daar moeten we nog wat op bedenken.
* **Errors tijdens de lijst aanmaken**: We moesten ook gaan nadenken over gevallen waarbij de gebruiker misschien wel de wifi connectie verliest tijden het aanmaken van een lijst. Wat gebeurd er dan met die lijst? Kan de gebruiker die terughalen? Daar moeten we ook aan denk.
* **Manier van presenteren:** Naast de code is er ook input gegeven op onze manier van presenteren. We kregen het advies om de volgende keer met 2 a 3 mensen een presentatie te geven. Aangezien niet iedereen aan het word is gekomen en het overbodig is om met een grote groep dit te verwoorden.

Dit zijn de belangrijkste punten die tijdens de sprint review naar voren kwamen en die we zullen overwegen voor verdere ontwikkeling en verbetering van de website.

## Feedback van andere groepen
* Comments publiek of prive?
* Toegevoegde comments, hoe komt dat eruit te zien?
* Hoeveel lijsten max toevoegen?
* Design uniek, erg mooi!!
* Alle bewaarde huizen witruimte naar kijken
* Lijstblokken grootte naar kijken, is misschien te groot
* Fontgrootte minimaal 16px
* [Oplossing feedback](https://github.com/Hadil24A/the-client-website/wiki/6.-Review-Opdrachtgever#oplossing-feedback)
* De fontgrootte gaan we vergroten en de witruimte gaan we gelijk maken. Verder gaan we "fake" comments neerzetten om te laten zien hoe dat er uit gaat zien. Verder gaan we meerdere opties bekijken voor de vormgeving van de lijstblokken design;
* Comments zijn openbaar voor de mensen waarmee de lijst is gedeeld;
* De maximaal aantal lijsten zijn 6 lijsten per gebruiker

## Waar ga je rekening mee houden?

# Accessibility van de vorige sprint
In de vorige sprint hebben wij een ontwerp gemaakt en aan Funda gepresenteerd. Alleen is deze wel goed toegankelijk? Laten we het anders even uittesten.

## Kleur contrast testen
Door middel van [Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/) kunnen we kijken of de elementen die we hebben gebruikt ook een goed contrast hebben. [Hier](https://samarafelladina.github.io/the-client-website/) kan je overgens de website zien die de vorige sprint is gemaakt. Laten we eens kijken of het contrast goed is hier.

<img width="auto" alt="screenshot website funda sp2" src="https://i.imgur.com/BeYTDFO.png"><br>

Hier kan je de verschillende kleurencombinaties zien van de website, dit zijn overgens ook de huisstijl kleuren die [Funda](www.funda.nl) gebruikt voor hun eigen pagina's

<img width="250" alt="CCA screenshot 1" src="https://i.imgur.com/05KbeLQ.png">
<img width="250" alt="CCA screenshot 2" src="https://i.imgur.com/R3a49mX.png">
<img width="250" alt="CCA screenshot 3" src="https://i.imgur.com/I28dm6S.png">
<img width="250" alt="CCA screenshot 4" src="https://i.imgur.com/bdjuvaE.png">
<img width="250" alt="CCA screenshot 5" src="https://i.imgur.com/EhkHS5g.png">

### Wat staat hier eigenlijk? 

Door de [Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/) te gebruiken kan je gemakkelijk zien of een kleur een goed contrast heeft. Dat is van belang voor mensen die (kleuren)blind of slechtziend zijn. Daarnaast is een goed contrast belangrijk om belangrijke objecten aan te duiden. In de CCA zie je natuurlijk de kleuren die zijn geselecteerd voor de test, maar daarnaast zie je ook de WCAG resultaten. Hierin word gekeken of het contrast voldoet aan de termen om goed toegankelijk te zijn. Je hebt de minimale eisen (de AA), dat zijn eigenlijk de eisen waar je sowieso aan moet voldoen om goed toegankelijk te zijn. En daarnaast de geavanceerde eisen (de AAA). Deze zijn goed om te doen, maar niet per se verplicht.

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/UMGYaG6.png">

> Hier kan je dus alle ratings zien die zijn gegeven, zoals je hier ziet zijn alle WCAG resultaten voldoende, waardoor deze combinatie goed toegankelijk is. 

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/wEmm5bB.png">

> In dit voorbeeld is alles onvoldoende, waardoor je dus moet kijken naar wanneer de ratio goed is om wel aan deze eisen te voldoen.

### huisstijlkleuren
Funda heeft natuurlijk zelf [huisstijlkleuren](https://brand.funda.nl/d/d9gw4zTPqYFU/brand-guide#/basics-1/kleur) aangeleverd, alleen zijn deze in de test die ik net heb gedaan niet goed. De combinaties die ik heb gemaakt met de elementen zijn niet goed. 

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/JrBwAIQ.png">

#### secundaire kleuren
Echter hebben we in de vorige sprint niet verder gekeken naar de primaire kleuren, daarom is het misschien ook een goed idee om naar de secundaire kleuren te kijken van Funda, hoe maken zij daar gebuik van?

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/95ND3vV.png">

## The A11y project
https://www.a11yproject.com/checklist/#color-contrast
>HIer moet je wat mee!!!

## Wat valt je op aan het contrast van de vorige sprint?
In de vorige sprint zijn er een aantal objecten met een goed contrast, maar er zijn ook genoeg die dit niet goed behouden, daarom is het goed om deze sprint te kijken naar een juist contrast en daarnaast de secundaire kleuren mee te nemen. 

# Bronnen
https://www.tpgi.com/color-contrast-checker/
https://github.com/SamaraFellaDina/the-client-website
https://samarafelladina.github.io/the-client-website/
https://brand.funda.nl/d/d9gw4zTPqYFU/brand-guide#/basics-1/kleur
www.funda.nl