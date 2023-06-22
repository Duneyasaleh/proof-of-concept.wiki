Tijdens de ontwikkeling van mijn project heb ik HTML, CSS en JavaScript toegepast. Ik heb me hierbij gehouden aan conventies en best practices om een gestructureerde en goed onderhouden codebase te creëren. Bovendien heb ik veel aandacht besteed aan het schrijven van toegankelijke code, zodat gebruikers met verschillende beperkingen de website gemakkelijk kunnen gebruiken.

Voor dit project heb ik gebruik gemaakt van Node.js en EJS om de backend en de views te beheren. De opdrachtgever heeft een JSON-bestand geleverd met daarin afbeeldingen en SVG-pictogrammen. Het was een uitdaging om de JSON-gegevens lokaal op te roepen en de structuur van de geleverde data van de opdrachtgever was niet erg duidelijk. Gelukkig kreeg ik hulp van Tolga, die me goed heeft uitgelegd hoe het werkt ect , ik heb mijn code uiteindelijk wel  begrijpen en verder gaan. 

```js
import data from '../Course/collections.json' assert { type: 'json' } 

index.get('/', (request, response) => { 
   const dataJson = './'
   response.render('index', {data: data, mainVisuals: mainVisuals, imageFiles: imageFiles})
      })  
```

Het was vooral lastig om de afbeeldingen uit de JSON-collectie op te halen. Met hulp van Krijn heb ik uiteindelijk de juiste oplossing gevonden. Ik moest de ID van de collectie linken aan de ID van de afbeeldingsbestanden en vervolgens controleren of deze overeenkwamen met de naam van de afbeelding. Als dat het geval was, kon ik de afbeelding toevoegen.

```js
var mainVisuals = {}
var imageFiles = {}
// Loop door alle included variabelen heen
data.included.forEach(element => {
   if (element.type == 'MainVisual') {
      mainVisuals[element.id] = element.relationships.image.data.id
   } else if (element.type == 'ImageFile') {
      imageFiles[element.id] = element.attributes.sourceSet
   }
})

```

```ejs
<img class="collection-view__img" srcset="/public/<%= imageFiles[mainVisuals[item.relationships.mainVisual.data.id]] %>" alt="#TODO" width="100" height="100">
```

Over het algemeen is het project goed verlopen. Ik heb GSAP ScrollTrigger gebruikt voor animaties, geïnspireerd door een online winkelervaring die ik met Rosa had. We zagen de animatie en vonden het erg leuk, dus ik wilde het graag nabouwen en als een extra functie aan mijn project toevoegen. Tijdens het bouwen van deze animatie ben ik echter wel op problemen gestuit. Gelukkig stond Cyd open voor dit soort vragen en heeft zij me geholpen om de problemen op te lossen.

```js

gsap.registerPlugin(ScrollTrigger);

let sections = gsap.utils.toArray(".panel");

gsap.to(sections, {
  xPercent: -100 * (sections.length - 1),
  ease: "none",
  scrollTrigger: {
    trigger: ".home-page-show",
    scrub: 0.5,
    snap: 1 / (sections.length - 1),
    start: "top",
    // base vertical scrolling on how wide the container is so it feels more natural.
    end: "bottom",
    // markers: true  als je wilt weten waar is de start en end 
  }
});

```