## Get started

Creee una página web (`index.html`) con el siguiente contenido:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <script src="https://d3js.org/d3.v5.min.js"></script>
    <title>Document</title>
</head>
<body>
    <div id="canvas">

    </div>
    <script src="app.js"></script>
</body>
</html>
```
En esta página todo el contenido será ubicado en el div con el id canvas.

Luego cree un archivo `app.js` en el que se incluirá el código para las visualizaciones.


### Selección de elementos

Con D3 se pueden seleccionar objetos del DOM de forma similar a como se hace con JQuery.

```javascript
const canvas = d3.select("#canvas");

const ul = canvas.append("ul");

ul.append("li").text("Item No. 1");
```

### Inclusión de elementos dinámicamente

```javascript
const canvas = d3.select("#canvas");

const data = [
    { name: "Juan", age: 3 },
    { name: "Jose", age: 3 },
    { name: "María", age: 3 },
    { name: "Sandra", age: 3 }
];

const ul = canvas.append("ul");

data.forEach(d => ul.append("li").text(d.name));
```

### Data binding

```javascript
const canvas = d3.select("#canvas");

const data = [
    { name: "Juan", age: 3 },
    { name: "Jose", age: 3 },
    { name: "María", age: 3 },
    { name: "Sandra", age: 3 }
];

const ul = canvas.append("ul");

const li = ul.selectAll("li").data(data);

li.enter()
    .append("li")
    .text(d => d.name);
```

## Barras con ejes

```javascript
const canvas = d3.select("#canvas");

const data = [
    {name: "Juan", age: 13},
    {name: "Jose", age: 30},
    {name: "Majo", age: 23},
    {name: "Sandra", age: 13},
    {name: "Juan1", age: 3},
    {name: "Jose1", age: 30},
    {name: "Majo1", age: 23},
    {name: "Sandra1", age: 13}
];

const width = 700;
const height = 500;
const margin = { top:10, left:50, bottom: 40, right: 10};
const iwidth = width - margin.left - margin.right;
const iheight = height - margin.top -margin.bottom;

const svg = canvas.append("svg");
svg.attr("width", width);
svg.attr("height", height);

let g = svg.append("g").attr("transform", `translate(${margin.left},${margin.top})`);

const y = d3.scaleLinear() 
    .domain([0, 30])
    .range([iheight, 0]);

const x = d3.scaleBand()
.domain(data.map(d => d.name) ) 
.range([0, iwidth])
.padding(0.1); 

const bars = g.selectAll("rect").data(data);

bars.enter().append("rect")
.attr("class", "bar")
.style("fill", "steelblue")
.attr("x", d => x(d.name))
.attr("y", d => y(d.age))
.attr("height", d => iheight - y(d.age))
.attr("width", x.bandwidth())  

g.append("g")
.classed("x--axis", true)
.call(d3.axisBottom(x))
.attr("transform", `translate(0, ${iheight})`);  

g.append("g")
.classed("y--axis", true)
.call(d3.axisLeft(y));

```