# Rio en de Dino: Het Grote Dinosaurussen Avontuur

Een educatief webspel waarmee kinderen van 4 tot 10 jaar spelenderwijs dinosaurussen leren kennen. Ze ontdekken, vergelijken en verzamelen als een echte Dino Detective. Het spel draait volledig in de browser, zonder installatie, en werkt op tablet, smartphone en computer.

## Wat het spel doet

Het kind kiest een leeftijdsniveau en het aantal vragen, en gaat daarna langs een reeks dinosaurussen. Bij elke dino verschijnt een vraag over wat hij at, hoe groot hij was, of hij kon vliegen of zwemmen, in welke tijd hij leefde, enzovoort. Goede antwoorden leveren schatten op (fossielen, eieren, botten, tanden, schubben en pootafdrukken), die het kind verzamelt in zijn eigen Dino Museum. Onderweg zijn er badges te verdienen en komen er babydino's uit verzamelde eieren.

De vragen worden automatisch gegenereerd uit een kennisdatabase van 40 dinosaurussen en aanverwante prehistorische dieren, dus elke ronde is anders.

## Niveaus

Het spel past zich aan de leeftijd aan:

- **4 tot 6 jaar** grote plaatjes, ja-of-nee-vragen, vragen worden voorgelezen
- **7 tot 8 jaar** drie antwoordmogelijkheden, meer variatie in vraagsoorten
- **9 tot 10 jaar** vier antwoordmogelijkheden, moeilijkere vragen en extra weetjes

## Kenmerken

- Veertig soortspecifieke dinosaurustekeningen, volledig in SVG getekend
- Automatisch gegenereerde vragen, afgestemd op het gekozen niveau
- Voorleesfunctie via spraaksynthese voor de jongste kinderen
- Geluidseffecten en sfeergeluiden, met een knop om alles uit te zetten
- Beloningssysteem met schatten, badges en uitkomende eieren
- Een Dino Museum waarin alle vondsten en ontdekte dino's worden bewaard
- Werkt op telefoon, tablet en computer
- Houdt rekening met de instelling voor verminderde beweging (prefers-reduced-motion)

## Online zetten via GitHub Pages

1. Maak een nieuwe repository aan op GitHub
2. Upload het bestand `index.html` (en eventueel deze `README.md`)
3. Ga in de repository naar **Settings** en daarna naar **Pages**
4. Kies bij **Source** de optie **Deploy from a branch**
5. Selecteer de branch `main` en de map `/ (root)`, en klik op **Save**
6. Na enkele minuten staat het spel online op `https://JOUWGEBRUIKERSNAAM.github.io/REPONAAM/`

## Lokaal uitproberen

Open het bestand `index.html` gewoon door erop te dubbelklikken. Het spel opent dan in je browser. Een internetverbinding is niet nodig, alles zit in dat ene bestand.

## Technisch

- Eén zelfstandig HTML-bestand, zonder externe bibliotheken of build-stap
- Vormgeving met CSS, logica met standaard JavaScript
- Geluid via de Web Audio API, voorlezen via de Web Speech API
- Geen cookies, geen tracking, geen opslag van gegevens buiten de browser

## Gebruik in de klas

Het spel is bruikbaar als zelfstandige ontdekactiviteit, in een hoekenwerking of op het digibord. De voorleesfunctie maakt het ook toegankelijk voor kinderen die nog niet vlot lezen. De drie niveaus laten differentiatie binnen dezelfde klas toe.

## Licentie

Voeg hier je gewenste licentie toe (bijvoorbeeld MIT of Creative Commons) voor je de repository publiek maakt.
