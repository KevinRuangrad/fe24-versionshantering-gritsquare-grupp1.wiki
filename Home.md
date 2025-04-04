# Introduktion

## Gritsquare Grupp 1

### Vår hemsida 
https://fe24-vh-gritsquare-grupp1.netlify.app/

***


**Gritsquare** är en interaktiv webbsida som gör det möjligt för användare att skriva in sitt namn och meddelande som sedan visas på hemsidan genom att hämta data från firebase REST API. Genom att använda firebase kan vi som programmerare ta hand om och spara information som användarna knappar in, och sedan visa det i realtid.

Wiki är skriven av Hampus Svensson. 


***
# Syfte
Detta projektet är en del av Grit Academy's Versionshanterings kurs.

***


## Gruppen består av:
* Kevin Ruangrad | Projektledare / JS
* Hampus Svensson | Firebase / JS / Wiki
* Marcel Cios | CSS
* Lareb Khalid | HTML

***
## Kommunikation & Planering 
I denna grupp har vi mestadels använt oss utav Discord, samt kommunicerat under handledningstid i skolan. Skisser och Mockups/Wireframes har använts som planeringsmedel. 


***
## Grafisk profil, Mockup & Wireframe

![429476631-036f509b-7447-480a-9e6a-f91dec29464d](https://github.com/user-attachments/assets/c5621c05-6595-41ee-a9f0-2d3e45061661)

![429475998-3f1ac479-5125-4a1c-a573-4c47c8ee8654](https://github.com/user-attachments/assets/153ba92e-386a-4b54-b773-1363afc29e35)

![429476115-19e440fe-6013-478b-8e48-9c84faf49bc2](https://github.com/user-attachments/assets/7fec060b-f31b-4f50-9478-d57c84975f31)

***

## Programmeringsspråk & API
Detta projekt består av programmeringsspråken HTML, CSS och JavaScript. 
API som använts är Firebase REST API: https://console.firebase.google.com/project/fe24-vs-grupp1-slutprojekt/database/fe24-vs-grupp1-slutprojekt-default-rtdb/data

## Struktur av projektet
###  Gritsquare
> **CSS - Mapp för applikationens stil.**

>  **JS - Mapp för JavaScript-filer**

> **index.html - Hemsidans startsida**

> **README.md - Övergripande dokumentation av projekt**

> **Wiki - Detaljerad dokumentation av projekt**

## Viktiga filer/mappar 
* **index.html** - Startsidan.
* **css/style.css** - Stil för applikationen, färger, positioner/layout.
* **API.js** - Hämtar data från firebase. Funktioner som visar, lägger till, och raderar meddelanden. 
* **main.js** - Mestadels av funktioner som klasskamrater implementerat. 


***
## Lista av implementerade funktioner

**Hampus Svensson** - Funktion som visar dagen/tiden när meddelanden läggs till.

**Marcel Cios** - Funktion som visar ett "message of the refresh" när sidan laddas om.

**Marcel Cios** - Funktion räknar antal ord i message med limit.

**Kevin Ruangrad** - Funktion som gör att meddelanden kan raderas.

**Gustav Vingren** - Funktion som gör att meddelandena skakar när ett meddelande läggs till eller när sidan laddas om.

**Gustav Vingren** - Funktion som gör att meddelandena får en slumpmässig färg. 

**Gustav Vingren** - Funktion som visar "OMG IT'S YOUR BIRTHDAY" om birthday skrivs som innehåll i meddelandet.

**Gustav Vingren** - Profanity filter.

**Ida Lindkvist** - Funktion som gör att fyrverkerier skjuts på skärmen när ett meddelande läggs till. 

**Linn Ahlrot** - Sökfunktion.

**Alrik He** - Funktion som sorterar efter datum, alfabetisk ordning och längd av meddelandet.
