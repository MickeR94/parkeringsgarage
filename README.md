# Övning 3: Det digitala parkeringsgaraget

## Introduktion
En övning i semantisk HTML, SEO och tillgänglighet (WCAG och ARIA) i fullstackutbildningen på Lexicon.
Uppdraget var att städa upp en påbörjad webbsida åt den fiktiva kunden SmartParking AB. Den tidigare
koden bestod av anonyma `<div>`-taggar, saknade metadata och gick inte att använda utan mus.

## Vad jag har gjort

### Semantisk HTML5
Jag har bytt ut de anonyma `<div>`-taggarna mot semantiska element: `<header>`, `<nav>`, `<main>`,
`<section>` och `<footer>`. Det gör sidan tydligare både för skärmläsare och sökmotorer.

### SEO
- En beskrivande `<title>` där ordet "Parkeringsgarage" kommer tidigt.
- En `<meta name="description">` på cirka 150 tecken som sammanfattar sidan.
- En logisk rubrikhierarki från `<h1>` och nedåt, utan att hoppa över någon nivå.

### Tillgänglighet
- Parkeringsrutorna är nu `<button>`-element, så att de går att nå med Tab-tangenten utan JavaScript.
- En tydlig, kontrasterande outline visar vilken ruta som har fokus.
- Varje ruta har en `aria-label` som berättar om den är ledig eller upptagen, till exempel
  "Parkeringsruta 1: Upptagen".
- Bil-emojin är gömd för skärmläsare med `aria-hidden="true"`, så att den inte läses upp i onödan.

## Resultat
Sidan når 100 poäng i både Accessibility och SEO i Lighthouse (Desktop) i enlgighet med uppgiftens krav.

![Lighthouse-resultat med 100 poäng i Accessibility och SEO](lighthouse-results.png)
