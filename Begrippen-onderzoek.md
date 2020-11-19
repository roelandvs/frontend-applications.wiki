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

<br>

## Life cycle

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

<br>

## Suspense

