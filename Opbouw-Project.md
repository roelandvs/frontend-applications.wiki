## Data doorgeven
In mijn `components` folder staat de pagina `Artikel.vue`. Dit is de pagina waar het artikel opgebouwd wordt, de `Graph.vue` component wordt ingeladen en de functies van de `dataFiltering.js` wordt ingeladen, om de data te filteren. Deze data wordt vervolgens doorgegeven aan Graph.vue zodat die de visualisatie in D3 kan maken en updaten. 

### Data binnenkrijgen
Eerst worden de functies geïnporteert om de data in de juiste vorm te krijgen:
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

In de `<template>` krijgt de component `Graph.vue` de data mee om er een visualisatie van te kunnen maken:
```html
<template>
  <Graph 
    :data="data"
  />
</template>
```
