[<img alt="Multi line" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/multi_line.jpg">](https://vizartjs.github.io/multi_line.html)
* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { MultiLine } from 'vizart-basic';
import 'vizart-basic/dist/vizart-basic.css';

const options = {
	chart: {
		height: 420,
			margin: { left: 30, right: 30, top: 10, bottom: 30 }
		},

	data: {
		s: { name: 'Department', type: 'string', accessor: 'dep'},
		x: { name: 'Age', type: 'string', accessor: 'age'},
		y: [ { name: 'Monthly Income', type: 'number', accessor: 'income'} ],
	},
	plots: {
		stackLayout: true,
		stackMethod: 'zero',
		curve: 'natural',
		strokeWidth: 2,
		opacityArea: 0.7
	}
};

const _data = [
	{ age: 19, income: 9, dep: 'science' }
]

const _chart = new MultiLine('#chart', options);
_chart.render(_data);
```
# API
Default Options:
```javascript
const DefaultOptions = {
  chart: {
    type: 'line_multi',
  },
  plots: {
    curve: 'linear',
    highlightNodeColor: '#F03E1E',
    strokeWidth: 3,
    showDots: false,
    dotRadius: 4,
  },
};
```
## areaOpacity
Area opacity, 1 by default
## curve
line curves, currently support:
* 'linear'
* 'linear'
* 'linear-closed'
* 'step'
* 'step-before'
* 'step-after'
* 'basis'
* 'basis-open'
* 'basis-closed'
* 'bundle'
* 'cardinal'
* 'cardinal-open'
* 'cardinal-closed'
* 'monotoneX'
* 'monotoneY'
* 'natural' 
* 'catmull-rom'
* 'catmull-rom-closed'
* 'catmull-rom-open'
## strokeWidth
line width, 4 by default
## nodeRadius
node radius, only take effect when node is displayed
## drawArea
Draw area?
## drawNode
Draw node or not