# Een introductie tot Svelte: Het JavaScript-framework voor front-endontwikkeling

![svelte-logo-horizontal](https://github.com/DennisHvA/web-app-from-scratch-2223/assets/94405795/d7ed122f-95bc-441b-9bdb-35fc3ad403d0)

Tijdens de minor heb ik kennis gemaakt met Svelte. Hierom leek het mij interessant om hierover iets te schrijven zodat ik andere studenten kan uitleggen dit ongeveveer is. 

Welkom bij deze introductie tot Svelte, een hyped JavaScript-framework voor front-endontwikkeling. Of je nu een ervaren ontwikkelaar bent die al bekend is met andere frameworks of een beginner die net begint met front-endontwikkeling, hoop ik met dit artikel uit te leggen wat de basisprincipes van Svelte te zijn. Dit door mijn kennis die ik de afgelopen weken heb opgedaan met Svelte.

## Wat is Svelte?

Svelte is een modern JavaScript-framework dat is ontworpen om het bouwen van webapplicaties efficiënter te maken. In tegenstelling tot traditionele frameworks zoals React of Vue, voert Svelte een bouwproces uit tijdens de ontwikkeling, waardoor er uiteindelijk kleinere en snellere webapplicaties worden geproduceerd.

Met Svelte kun je op een makkelijke manier componenten bouwen, vergelijkbaar met andere frameworks. Componenten zijn herbruikbare bouwstenen van een webapplicatie die bestaan uit HTML, CSS en JavaScript-logica. Het verschil met Svelte is dat de componenten worden omgezet in efficiënte JavaScript-code tijdens het bouwproces, waardoor de prestaties worden geoptimaliseerd.

## De voordelen van Svelte

* Kleinere bundelgrootte: Svelte genereert geoptimaliseerde JavaScript-code, wat resulteert in kleinere bestandsgroottes voor je webapplicaties. Dit is vooral gunstig voor gebruikers met langzame internetverbindingen of mobiele apparaten.
* Hoge prestaties: Doordat de omzetting naar JavaScript tijdens het bouwproces plaatsvindt, worden runtime-overhead en onnodige taken verminderd. Hierdoor kunnen Svelte-applicaties sneller worden geladen en soepeler worden uitgevoerd.
* Eenvoudige syntax: Svelte maakt gebruik van een eenvoudige syntax die gemakkelijk te leren is, zelfs voor beginners. Het biedt duidelijke en beknopte manieren om componenten te definiëren en interacties toe te voegen.
* Herbruikbaarheid van code: Net als andere frameworks ondersteunt Svelte het concept van herbruikbare componenten. Dit betekent dat je stukjes code kunt maken die je in verschillende delen van je applicatie kunt gebruiken.

## Aan de slag met Svelte

Om met Svelte aan de slag te gaan, zijn er een paar stappen die je moet volgen:

1. Installeer Node.js: Svelte vereist Node.js, een JavaScript-runtime die wordt gebruikt om Svelte-applicaties te bouwen en te draaien. Ga naar [nodejs.org](https://nodejs.org/) en volg de instructies om Node.js op je computer te installeren.
2. Maak een nieuw Svelte-project: Gebruik de command line om een nieuw Svelte-project te genereren. Hiermee krijg je een basisstructuur en bestandsindeling voor je project.
3. Werk met componenten: In Svelte bouw je je applicatie door het maken van herbruikbare componenten. Een component in Svelte bestaat uit drie delen: HTML, CSS en JavaScript. Je kunt een nieuw component maken door een .svelte-bestand aan te maken en code toe te voegen.
Bijvoorbeeld, om een knopcomponent te maken, kun je een nieuw bestand genaamd Button.svelte maken en de volgende code toevoegen:

```html
<script>
  export let text;
</script>

<style>
  button {
    background-color: #007bff;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
  }
</style>

<button>{text}</button>
```

In dit voorbeeld is er een script waarin de text variabele wordt geëxporteerd zodat de waarde kan worden doorgegeven aan het component bij het gebruik ervan. Verder is er in de style tag styling toegevoegd. Ten slotte wordt de knop weergegeven in de HTML, waarbij de waarde van text wordt weergegeven als de inhoud van de knop.

Je kunt dit component vervolgens gebruiken in andere delen van je applicatie door het te importeren en de text-prop in te stellen:

```html
<script>
  import Button from './Button.svelte';
</script>

<Button text="Klik hier" />
```

Hier importeren we het Button-component vanuit het Button.svelte-bestand en gebruiken we het in onze applicatie en geven we text een waarde: "Klik hier". Dit zal een knop weergeven met de tekst "Klik hier".

Op deze manier kun je steeds complexere componenten maken en deze op verschillende plaatsen in je applicatie gebruiken. Dit bevordert de herbruikbaarheid van code en maakt het gemakkelijk om je applicatie modulair te houden.
Dit zijn de basisprincipes van het werken met Svelte. Naarmate je verder leert, kun je dieper ingaan op geavanceerdere concepten en functies van Svelte.

Na een paar weken gebruik te maken van Svelte kan ik zeggen dat het een erg fijn framework wat goed helpt om efficiënter code te schrijven. Ik vond het makkelijk om te begrijpen en als ik iets niet snapte kon vrijwel altijd het antwoord in de docs of in de tutorials vinden. Wat ik vooral fijn vond is dat alles erg lijkt op vanilla code. Ik heb een keer geprobeerd om React te leren, maar dit vond ik erg lastig omdat ik principes moest leren die ik niet met vanilla code gebruikte. 

Svelte is een krachtig en veelbelovend framework dat het bouwen van webapplicaties vereenvoudigt en optimaliseert. Met een beetje oefening kun je snel productieve en prestatiegerichte applicaties maken. Veel plezier met het verkennen van Svelte!

Bronnen:

* [Svelte website](https://svelte.dev/): De officiële website van Svelte biedt uitgebreide documentatie, tutorials en voorbeelden die zijn gebruikt om de basisprincipes van Svelte te begrijpen en te beschrijven.
* [Svelte tutorial op de website van Svelte](https://svelte.dev/tutorial): De officiële tutorial van Svelte op hun website is een echte aanrader om meer te leren over het werken met Svelte. 