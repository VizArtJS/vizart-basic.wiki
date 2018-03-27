# API changes
v2 internally deprecates ES6 class inheritance and adopts object composition.
<br/>
Do a global search and replace will seamlessly upgrade to v2. all chart names are in camelCase, no ```new``` operator is needed anymore.
```
// v1
import { Bar } from 'vizart-basic';
const chart = new Bar(domId, options);

// v2
import { bar } from 'vizart-basic';
const chart = bar(domId, options);
```
chart names:

| v1        | v2           |
| ------------- | ------------- |
| Bar      | bar |
| Area      | area      | 
| Line | line      |
| Pie | pie      |
| Row | row      |
| Scatter | scatter|
| Stream | stream  |
| Corona | corona  |
| StackedBar | stackedBar      |
| StackedArea | stackedArea      |
| MultiLine | multiLine      |

# API Changes
```
//v1
transitionColor
//v2
color
```
# New API
## stackedArea
* ```group()``` transit to group layout
* ```stack()``` transit to stack layout
* ```expand()``` transit to expand layout

## stream
* ```wiggle()``` transit to wiggle layout
* ```silhouette()``` transit to silhouette layout
* ```divergent()``` transit to divergent layout

## stackedBar
* ```group()``` transit to group layout
* ```stack()``` transit to stack layout
* ```expand()``` transit to expand layout