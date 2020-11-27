## Graph.vue
Mijn coolste component is de `Graph.vue` component. In dit component maak ik en update ik de D3 datavisualisatie. Met Vue stuur ik naar deze component de data en ontvang ik deze als prop. Ik vind dit het coolste component aangezien ik hier gebruik maar van `prop`, `state`, een `event listener` en maak ik gebruik van de Vue `life-cycle`.

### Prop
De prop in dit component is de data. Deze ontvangt de data vanuit de `Artikel.vue` pagina: 
```js
props: [
  'data'
]
```
De waarde van deze prop wordt async ingeladen dus daar moet rekening mee gehouden worden. 

### State
Ik gebruik state door middel van `ref()`. Deze gebruik ik om te kijken of er in de DOM een aanpassing gedaan wordt die de dataset moet veranderen. De ref() zelf ziet er zo uit:
```js
setup() {
  let currentColumn = ref("Steden");
  return {
    currentColumn
  };
}
```
Deze zet de begin state dus op `"Steden"`. Vervolgens kan je deze state aanpassen door het gebruik van een event listener in `<template>`

### Event-listener
De event listener kijkt in HTML dus naar of er geklikt wordt op een van de twee buttons. Als dit het geval is dan wordt de functie `updateAxis` getriggerd. Deze functie staat in methods:
```html
<template>
  <h3>Rolstoel toegankelijke parkeerplaatsen in {{ currentColumn }}</h3>

  <div class="btn-group">
    <button @click="updateAxis">Steden</button>
    <button @click="updateAxis">Provincies</button>
  </div>
  <svg></svg>

</template>

methods: {
  //e is an event
  updateAxis(e) {
    //target is the source of event
    if (e.target.innerText === "Steden") {
      this.currentColumn = "Steden"
    } else {
      this.currentColumn = "Provincies"
    }
  }
}
```

### Life-Cycle
Ik selecteer op deze pagina 2 van de life-cycle hooks van Vue: `mounted` en `updated`. De mounted life cycle hook gebruik ik om alle svg elementen te creëren die ik slecht een keer wil maken. Deze wil ik niet bij de updated opnieuw creëren. In `mounted` life-cycle hook staat dit:
```js
mounted() {
  //Here is the d3 code that only needs to run once
  const svg = select('svg')

  svg
    .attr('viewBox', `0 0 ${width} ${height}`)

  //adds margin to group g
  const g = svg.append('g')
    .attr('transform', `translate(${margin.left}, ${margin.top})`);

  g.append('g').attr('class', 'axis-left');
  g.append('g').attr('class', 'axis-bottom');

  select('#app')
    .append('div')
    .attr('class', 'tooltip')
    .style('opacity', 0);
}
```

In de `update()` functie voer ik alles uit dat ik wil updaten nadat de de dataset wordt aangepast door de event listener. Hierin gaat het dus om het overnieuw tekenen van de bars en de assen nieuwe waardes meegeven:
```js
updated() {
  let column = this.currentColumn;
  // Selects which dataset is being used
  let data = column === 'Steden' ? this.data[0] : this.data[1]
  const g = select('svg > g');
  //bepaald wat de schaal is van de x-as
  const xScale = scaleLinear()
    .domain([0, max(data, row => row.capacity)])
    .range([0, innerWidth]);

  //bepaald wat de schaal is van de y-as en of er state
  const yScale = scaleBand()
    .domain(data.map(row => column === 'Steden' ?  row.city : row.state))
    .range([0, innerHeight])
    .padding(0.2)

  //call is a function that takes a function, and envokes it with the selection before the .call
  //y-as
  g.select('.axis-left').call(axisLeft(yScale))
    .selectAll('.tick line')
    .remove();

  //x-as
  g.select('.axis-bottom').call(axisBottom(xScale))
    .attr('transform', `translate(0, ${innerHeight})`)
    .append('text')
      .attr('y', 50)
      .attr('x', innerHeight / 2 + 90)
      .attr('class', 'label')
      .text('Aantal parkeerplaatsen (rolstoel toegankelijk)')

  g.selectAll('rect').data(data)
    //join is enter update and remove combined    
    .join('rect')
      .attr('y', row => yScale(column === 'Steden' ? row.city : row.state))
      .attr('width', row => xScale(row.capacity))
      .attr('height', yScale.bandwidth())
      .attr('fill', 'coral')
      .attr('class', 'rect');

  g.selectAll(".rect")
    .on("mouseover", (e, data) => {
      select('.tooltip').html(
        data.parkingAreas ?
        '<h4>Parkeerlocaties:</h4>' + `${data.parkingAreas.map(item =>'<p>' + item.road + ' (' + item.postcode + ')' + ': ' + item.capacity + '</p>')}` :
        '<h4>Capaciteit steden:</h4>' + `${data.citiesInState.map(item =>'<p>' + item.city + ': ' + item.capacity + '</p>')}`
      )
      .style('left', `${e.pageX}px`)
      .style('top', `${e.pageY - 28}px`)
      .style('opacity', .9)
    })
    .on("mouseout", () => {
      select('.tooltip').style('opacity', 0);
    });

   g.append('text')
  }
};
```

