[<img alt="Row" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/row.jpg">](https://vizartjs.github.io/row.html)
* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { Row } from 'vizart-basic';
import 'vizart-basic/dist/vizart-basic.css';

const options = {
	chart: {
		height: 420,
		margin: { left: 30, right: 30, top: 10, bottom: 30 }
	},

	data: {
		x: { accessor: 'age', type: 'number', name: 'Age' },
		y: [ { accessor: 'income', type: 'number', name: 'Monthly Income' } ]
	},
};

const fakeData = [
	{ age: 19, income: 9 }
]

const _chart = new Row('#chart', options);
_chart.render(fakeData);
```
# API
Default options:
```javascript
const DefaultOpt = {
  chart: { type: 'row' },
  plots: {
    barLabel: {
      enabled: false,
      color: 'black',
    },
    metricLabel: {
      enabled: false,
      color: 'black',
      offset: 10,
    },

    enableMiniBar: true,
    miniBarWidth: 50,
  },
};
```
## enableMiniBar
Display mini bar?
## miniBarWidth
Mini bar width, will take effect only when enableMiniBar is true
## barLabel.enabled
enable the dimension label within bars or not.
## barLabel.color
color of bar label
## metricLabel.enabled
display metric label on top of bars?
## metricLabel.color 
color of metric label
## metricLabel.offset
Metric label offset against bar top