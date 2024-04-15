# Performance Test 
Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.
De site die ik heb gekozen is [Twitch](https://www.twitch.tv/), deze heb ik in PageSPeed Insights geplakt en kreeg een aantal bevindingen.

## Performance test & Internet snelheid
Doe een performance test en onderzoek hoe websites werken als iemand met een hele lage internet snelheid een website bezoekt.
> Desktop version
<img src="https://github.com/Hadil24A/break-the-web/assets/144008714/e5edd993-1b23-4994-8a55-ad216b5c38b3" width="300px"> 

> Mobile version 
<img src="https://github.com/Hadil24A/break-the-web/assets/144008714/d556dbc6-192f-45a2-8195-8fbbf9e7cc9c" width="300px"> 

De mobiele versie had een hogere score, namelijk 63 en de desktop versie had een score van 29.
De metrics die erbij staan zijn _'De eerste weergave met content'_, _'Totale blokkeertijd'_, _'Snelheidsindex'_, _'Grootste weergave met content'_ en _'Cumulatieve indelingsverschuiving'_. 

### First Contentful Paint (FCP)
De eerste weergave met content is op mobile maar 1,3 seconden dat is vrij snel tot de eerste tekst of afbeelding wordt weergegeven. 
De eerste weergave met content is op desktop maar 0,3 seconden dat is nog sneller tot de eerste tekst of afbeelding wordt weergegeven. 

### Total Blocking Time
De totale blokkeertijd is de som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief. Dat is op de mobile version 3,920ms. Op de desktop is dat 1,750ms.

### Speedindex
Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. Op de mobile version is de speedindex 6,1 en de desktop version heeft een speedindex score van 4,1.

### Largest Contentful Paint (LCP)
De Largest Contentful Paint geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven. De mobile version heeft een score van 2,3s en de desktop version heeft een score van 4,6s. 


### Cumulative Layout Shift
De Cumulative Layout Shift meet beweging van de zichtbare elementen binnen de viewport. Op de mobile is dat 0 en op de desktop is dat 0,198. 

## Diagnostics 
<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/c07e5cb9-7226-4910-94c5-6077bdbd1c07" width="300px">

## JavaScript (volledig)
De site laadt niet.
 
<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/43bb6ba5-82c2-48c3-8685-382803e5a47c" width="300px">

## Content/Ad blockers
De ad blocker heeft op deze site niets geblokkeerd. Alleen krijg je af en toe minder reclame tijdens de live streams.

# Site 2: Home Instead
De tweede site die ik heb gekozen is [Home Instead](https://www.homeinstead.nl/), deze heb ik in PageSPeed Insights geplakt en kreeg een aantal bevindingen.

## Performance test & Internet snelheid
> Desktop version
<img src="https://github.com/Hadil24A/break-the-web/assets/144008714/2153ac13-c85b-4ff2-876e-634d4e646bbf" width="300px"> 

> Mobile version 
<img src="https://github.com/Hadil24A/break-the-web/assets/144008714/1e59e324-771b-44d7-81d1-5d9008d8eac8" width="300px"> 

De desktop versie had een hogere score, namelijk 84 en de mobiele versie had een score van 15.
De metrics die erbij staan zijn _'De eerste weergave met content'_, _'Totale blokkeertijd'_, _'Snelheidsindex'_, _'Grootste weergave met content'_ en _'Cumulatieve indelingsverschuiving'_. 

### First Contentful Paint (FCP)
De eerste weergave met content is op mobile 2,9 seconden dat betekent dat het langer duurt tot de eerste tekst of afbeelding wordt weergegeven. 
De eerste weergave met content is op desktop maar 0,8 seconden dat is sneller tot de eerste tekst of afbeelding wordt weergegeven. 

### Total Blocking Time
De totale blokkeertijd is de som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief. Dat is op de mobile version 2,020ms. Op de desktop is dat 50ms.

### Speedindex
Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. Op de mobile version is de speedindex 6,9 en de desktop version heeft een speedindex score van 1,6.

### Largest Contentful Paint (LCP)
De Largest Contentful Paint geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven. De mobile version heeft een score van 8,3s en de desktop version heeft een score van 1,9s. 


### Cumulative Layout Shift
De Cumulative Layout Shift meet beweging van de zichtbare elementen binnen de viewport. Op de mobile is dat 0,537 en op de desktop is dat 0,138. 

## Content/Ad blockers
De ad blocker heeft op deze site niets geblokkeerd. Er zijn geen ads.

## JavaScript (volledig)
Zonder JavaScript worden de images niet geladen.
<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/914a7139-85ee-44cb-adf3-f7eb4c0a771d" width="300px">

> Met JavaScript

<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/de75c15c-3f79-4dc0-8d64-4f770fd5e077" width="300px">

> Zonder JavaScript

<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/7de6c813-1c7c-4b14-9c31-a89692b3a178" width="300px">

Het logo blijft even groot. Een kruisje is tien zien op de 'loop' svg bij de zoekbalk. 
Deze code is ook te zien in plaats van de search suggesties:
```
{{ option.city }}, {{ option.municipality }} {{ option.zipcode }}
```

## Afbeeldingen

Als de afbeeldingen worden uitgeschakeld krijg je ook geen alt tekst te zien, behalve in de header en footer.

<img src= "https://github.com/Hadil24A/break-the-web/assets/144008714/b2bf7f7e-a745-4d30-833c-2622c538611f" width="300px">
