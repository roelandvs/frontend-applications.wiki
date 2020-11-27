## Data volgorde
In mijn `components` folder staat de pagina `Artikel.vue`. Dit is de pagina waar het artikel wordt opgebouwd, de `Graph.vue` component wordt ingeladen en de functies van de `dataFiltering.js` wordt ingeladen, om de data te filteren. Deze data wordt vervolgens doorgegeven aan Graph.vue zodat die de visualisatie in D3 kan maken en updaten. 

### Data binnenkrijgen
Eerst worden de functies geïmporteerd om de data in de juiste vorm te krijgen. Deze functies fetchen en filteren de data van API's:
```js
import { 
  getData,
  makeJSON,
  filterEntries,
  mergeObjects,
  filterGeoLocations,
  mergeGeoData,
  filterAllEntries,
  mergeCities,
  mergeStates
 } from "@/utils/dataFiltering.js";
```

Deze functies worden in `setup()` aangeroepen, om vervolgens de variabele data een waarde te kunnen geven:

([Hier](https://github.com/roelandvs/frontend-applications/blob/main/src/utils/dataFiltering.js) kun je de filter functies bekijken.
```js
setup() {
let data = ref([]);
  getData(endpoints)
    .then(makeJSON)
    .then(RDWData => filterEntries(RDWData, usefullColumns))
    .then(mergeObjects)
    .then(filterGeoLocations)
    .then(RDWFilteredData => mergeGeoData(RDWFilteredData, geoData))
    .then(filterAllEntries)
    .then(mergeCities)
    .then(mergeStates)
    .then(completedData => {
      data.value = completedData;
    })
    .catch(error => console.log(error))

    return { data };
}
```
Deze variabele is een `ref()` omdat het een reactive variabel moet zijn. Hij heeft dus een `state`. Dit is nodig omdat de `data` variabel in eerste instantie geen waarde heeft. Deze krijgt `data` pas later toegewezen omdat het inladen van de datasets async gaat. Vervolgens wordt `data` gereturnt zodat deze in `<template>` toegankelijk wordt.

### Data doorgeven

In de `<template>` krijgt de component `Graph.vue` de data mee om er een visualisatie van te kunnen maken:
```html
<template>
  <Graph 
    :data="data"
  />
</template>
```

### Data gebruiken

In de component `Graph.vue` wordt data als `prop` ingeladen. Deze prop is echter niet gelijk te gebruiken. De data prop heeft namelijk niet gelijk een waarde. Het duurt even voordat de correcte data aan de prop gekoppeld wordt. 
```js
props: [
  'data'
]
```
Daarom heb ik prop in de `update()` functie staan die de `data` prop update zodra deze data mee krijgt.
```js
updated() {
    let data = this.data;
}
```
Helaas bestaat mijn data uit twee datasets (twee arrays), en in `update()` moet wel de juiste dataset gebruikt worden. Daarom wordt de waarde van data bepaald op basis van welke de interactie vanuit HTML. In HTML kan je door op een button te klikken de waarde van `currentColumn` bepalen. De waarde van `currentColumn` geeft aan welke dataset gebruikt moet worden in de `update()` functie:
```js
updated() {
  let column = this.currentColumn;
  // Selects which dataset is being used
  let data = column === 'Steden' ? this.data[0] : this.data[1]
}
```
Meer informatie over hoe de datavisualisatie vervolgens update is te vinden [hier](https://github.com/roelandvs/frontend-data/wiki/Update-Pattern-D3)

