## Props
`props` (properties) zijn de manier waarop data van parent components naar de children components wordt doorgegeven. Deze componenten vormen samen een tree waarbij de data vanuit de top van de tree komt. 

In Vue voeg je de props toe aan components in de `<template>` sectie. Hierin staat de code die vergelijkbaar is met HTML. 
```html
<template>
  <my-component nice-prop="hello world"></my-component>
</template>
```
In dit voorbeeld wordt `nice-prop` toegevoegd aan `my-component` en is het daar binnen dus ook toegankelijk. Een prop moet je echter niet aanpassen aangezien dit voor problemen kan zorgen met parent elementen, hier komt `data` goed te pas.

<br>

## Data
`data` is de `memory` van een component. Hier sla je de data op en andere variabele die je wil bijhouden. 
```js
// Our data object
var data = { a: 1 }

// The object is added to a Vue instance
var vm = new Vue({
  data: data
})

// Getting the property on the instance
// returns the one from the original data
vm.a == data.a // => true

// Setting the property on the instance
// also affects the original data
vm.a = 2
data.a // => 2

// ... and vice-versa
data.a = 3
vm.a // => 3
```
De data binnen `export default {}` is privé en dus alleen toegankelijk binnen het component dat er boven staat. Als je dus data wil meegeven aan een component kun je props gebruiken om deze data down the tree kunnen mee te geven. 

<br>

## State
`state` is volgens [Vue School](https://vueschool.io/articles/vuejs-tutorials/deep-dive-into-vue-state-management/) "the state of a certain application is a unique set of data that can be used to recreate how it looks like at a given moment". De `state` van bepaalde data moet anders behandeld worden. Daarom is er onderscheid tussen `local` en `shared` state.

### Local State
local data wordt gebruikt in components in de `data` property. De waarde van deze data beperkt zich binnen de scope van het component. Een veelgebruikte manier van local storage is het opslaan van de state van onderdelen van de user interface zoals of een dropdown dicht of open is. Zoals hier:
```js
<template>
  <div>
    <p>
        Once upone a time... 
        <button @click="showMore = true">Read more</button>
    </p>
    <p v-show="showMore">...in Vueland!</p>
  </div>
</template>

<script>
export default {
  data () {
    return {
      showMore: false
    }
  }
}
</script>
```
Zodra je applicatie uitgebreider begint te worden zal het voor problemen kunnen zorgen als je veel data lokaal blijft opslaan. Er zijn twee grote problemen die ontstaan: `repetition` en `desynchronization`.

**Repetition** is het opnieuw schrijven van dezelfde code. Dit gebeurd als je in een component dezelfde data inlaad als in een ander bestand. Het is niet net en handig om overal dezelfde code blijft herhalen.

**Desynchronization** is dat de staat van iets op verschillende plekken in je applicatie anders is. Dit is een gevolg van repetition. Als meerdere componenten een andere state hebben kunnen er meerdere versies ontstaan van dezelfde data. 

(Bron)[https://vueschool.io/articles/vuejs-tutorials/deep-dive-into-vue-state-management/]

<br>

## Lifecycle
Een lifecycle wordt automatisch uitgevoerd door je framework. Het gevolg van een lifecycle is dat data gecontroleerd wordt op veranderingen en als dit het geval is dan worden de veranderingen opnieuw gerenderd in de user interface. Deze lifecycle hooks bestaan uit 8 methods: 
1. `Before create`: Deze lifecycle hook wordt uitgevoerd voordat een Vue pagina is initialized.
2. `Created`: Nadat de Vue instance is initialized wordt deze hook uitgevoerd. Dingen zoals computed properties, watchers, events, data properties and manipulations zijn begonnen. Echter is de Vue pagina nog niet `mounted`. De DOM kan nog niet gemanipuleerd worden.
3. `Before mount`: Zoals de naam zegt wordt deze hook vlak voordat de DOM mounted is. De DOM kan dus nog steeds niet gemanipuleerd worden, element property is nog niet beschikbaar. 
4. `Mounted`: Hier wordt het component of een andere component in het project functioneel en kan deze nu worden gebruikt. De gegevens worden in de template gepast, het DOM-element is vervangen door element met data en kan hier nu worden gemanipuleerd, het element property is nu beschikbaar voor gebruik.
Dit is de standaardlocatie voor elk project dat met de Vue CLI is gemaakt, omdat het mounting al is uitgevoerd in het bestand main.js.  

5. `Before update`: Deze hook begint wanneer er aanpassingen gedaan worden aan de data die invloed hebben op de DOM. Deze stage wordt vaak gebruikt om event listeners te verwijderen voordat de data aangepast wordt.
6. `Updated`: Deze hook wordt uitgevoerd nadat de DOM is geüpdate. 
7. `Before destroy`: Tijdens deze hook zijn alle functionaliteiten van een prop nog beschikbaar. Deze fase wordt gebruikt om resource management te regelen en variabelen te verwijderen. 
8. `Destroyed`: Dit is de laatste fase van de Vue lifecycle. Hier zijn alle child elementen van Vue instances verwijderd. Dingen zoals listeners zijn niet meer beschikbaar.

[Bron](https://blog.logrocket.com/introduction-to-vue-lifecycle-hooks/)

<br>

## Reactive
Bij Vue hoef je vaak niet na te denken over wanneer een component zichzelf zal updaten en veranderingen rendered op je scherm. Dit komt doordat Vue `reactive` is. Zolang je een `reactive property` aanpast zal Vue dit automatisch bijhouden. Reactive properties zijn: `props`, `computed props`, en alles in `data`. 

### Naming Conventions
Bij deze reactive data die binnen `export default {}` staat is het belangrijk om op de benamingen te letten. Bijvoorbeeld bij deze code:
```js
export default {
  props: ['propA', 'propB'],
  data() {
    return {
      dataA: 'hello',
      dataB: 'world',
    };
  },
};
```
Als je deze data en props binnen een method zou willen gebruiken hoef je niet `this.props.propA` or `this.data.dataA` te gebruiken. Bij props en data geeft Vue de mogelijkheid om ze zo aan te spreken: `this.propA` or `this.dataA`. Hierbij moet je dus wel opletten dat je niet dezelfde benamingen gebruikt.

<br>

## Hooks

<br>

## Methods
In `methods` plaats je de functies van de event listeners. Als je dus in het `<template>` deel eventlisteners plaatst op elementen, dan staat de functie in methods zoals bij deze code:
```js
var vm = new Vue({
  el: '#example',
  data: {
    name: 'Vue.js'
  },
  // define methods under the `methods` object
  methods: {
    greet: function (event) {
      // `this` inside methods point to the Vue instance
      alert('Hello ' + this.name + '!')
      // `event` is the native DOM event
      alert(event.target.tagName)
    }
  }
})
// you can invoke methods in JavaScript too
vm.greet() // -> 'Hello Vue.js!'
```
[Bron](https://v1.vuejs.org/guide/events.html)

<br>

## Suspense
`Suspense` is een speciaal component dat een fallback rendered totdat een conditie waar is. Zo kun je met async ingeladen data iets tonen ipv niks totdat het ingeladen is. De async functies staan meestal binnen de `setup()` functie

[Bron](https://vueschool.io/articles/vuejs-tutorials/suspense-new-feature-in-vue-3/)

