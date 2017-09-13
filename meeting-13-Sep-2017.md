To do

- change the colour of 'Caribbean' to purple.

- move all the filters to the top and arrange horizontally.

- move css code to a .css file and javascript code to .js file.

- change the width of the svg element to percentage (not fixed number of pixels).

- link the line chart data selection with that of the radviz, i.e., no separate filter selection for line chart.

For each of the country in the filtered 'dataset', create three lines for BP, O, and DB each. 
```js
for each of the countries {
   draw a line for BP;
   draw a line for O;
   draw a line for DB;
}
```

To draw the three lines for a country
```js
filter the data so it only has the values of that country (the 'd' below);
var line = d3.svg.line()
    .interpolate("cardinal")
    .x(function(d) { return x(d.year); })
    .y(function(d) { return y(d.BPvalue); });

var line = d3.svg.line()
    .interpolate("cardinal")
    .x(function(d) { return x(d.year); })
    .y(function(d) { return y(d.Ovalue); });

var line = d3.svg.line()
    .interpolate("cardinal")
    .x(function(d) { return x(d.year); })
    .y(function(d) { return y(d.DBvalue); });

```