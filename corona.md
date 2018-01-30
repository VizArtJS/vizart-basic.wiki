# Corona is Fun!
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/corona.jpg">](https://vizartjs.github.io/corona.html)

[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-1.png"  width="200">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-2.png"  width="240">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-3.png"  width="240">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-4.png"  width="200">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-5.png"  width="200">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-6.png"  width="200">](https://vizartjs.github.io/corona.html)
[<img alt="Corona" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/corona/corona-7.png"  width="200">](https://vizartjs.github.io/corona.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { Corona } from 'vizart-basic';
import 'vizart-basic/dist/vizart-basic.css';

const options = {
	chart: {
		height: 420,
			margin: { left: 30, right: 30, top: 10, bottom: 30 }
		},

	data: {
		s: { name: 'Department', type: 'string', accessor: 'dep'},
		x:
			{ name: 'Age', type: 'string', accessor: 'age'}
		,
		y: [
			{ name: 'Monthly Income', type: 'number', accessor: 'income'}
		],
	},

	plots: {
		levels: 0,				//How many levels or inner circles should there be drawn
		maxValue: 0, 			//What is the value that the biggest circle will represent
		labelFactor: 1.15, 	//How much farther than the radius of the outer circle should the labels be placed
		wrapWidth: 60, 		//The number of pixels after which a label needs to be given a new line
		opacityArea: 0.35, 	//The opacity of the area of the blob
		dotRadius: 4, 			//The size of the colored circles of each blog
		opacityCircles: 0.1, 	//The opacity of the circles of each blob
		strokeWidth: 2, 		//The width of the stroke around each blob
		innerRadiusRatio: 0.4,
		showDots: false,
		sortArea: true, // show smallest area on top
		stackLayout: false, // stack areas
		stackMethod: 'expand',
		isArea: true	//If true the area and stroke will follow a round path (cardinal-closed),
	}
};

const _data = [
	{ age: 19, income: 9, dep: 'science' }
]

const _chart = new Corona('#chart', options);
_chart.render(_data);
			
```
# API
Default options:
```javascript
const CoronaOptions = {
  chart: {
    type: 'corona',
    margin: {
      top: 10,
      bottom: 10,
      left: 10,
      right: 10,
    },
  },
  plots: {
    levels: 0, //How many levels or inner circles should there be drawn
    levelColor: '#CDCDCD',
    levelLabelColor: '#737373',
    levelLabelPosition: 'top', //'top', 'bottom', 'right'
    levelLabel: null,

    axisLabel: null,
    axisLabelColor: '#737373',
    axisLabelOffset: 15, //How much farther than the radius of the outer circle should the labels be placed

    highlightStrokeColor: '#000000',
    highlightNodeColor: '#F03E1E',
    highlightLabelColor: '#000000',

    strokeOpacity: 0,
    strokeWidth: 4, //The width of the stroke around each blob

    areaOpacity: 0.35, //The opacity of the area of the blob,
    gradientArea: true,

    drawBoundary: true,
    boundaryOffset: 10,
    boundaryOpacity: 0.5,
    boundaryGradient: ['white', '#eb3ba6'],

    innerRadiusRatio: 0.4,
    outerRadiusMargin: 10,

    stackLayout: false, // stack areas
    stackMethod: Stacks.Zero,
    isArea: true, //If true the area and stroke will follow a round path (cardinal-closed),
  },
};
```
## levels
How many levels or inner circles should there be drawn
## levelColor
Level color
## levelLabelColor
Colors of level labels
## levelLabelPosition
Position of level labels, could be: 'top', 'bottom', 'right'
## levelLabel
Display level label?

## axisLabel
display axis label?
## axisLabelColor
axis label color
## axisLabelOffset
How much farther than the radius of the outer circle should the labels be placed
## highlightStrokeColor
When user hovers a layer, layer's outer line gets highlighted
## highlightNodeColor
When user hovers a layer, layer's control nodes get highlighted
## highlightLabelColor
When user hovers a layer, layer's label nodes get highlighted
## strokeOpacity
Stroke opacity
## strokeWidth
The width of the stroke around each blob
## areaOpacity
The opacity of the area of the blob,
## gradientArea
Fill area with gradient colors
## drawBoundary
Draw boundary
## boundaryOffset
boundary offset
## boundaryOpacity
boundary offset
## boundaryGradient
Fill boundary with gradient colors ['white', '#eb3ba6']
## innerRadiusRatio
inner radius ratio
## outerRadiusMargin
outer radius margin
## stackLayout 
stack areas?
##  stackMethod
'zero' by default
## isArea
If true the area and stroke will follow a round path (cardinal-closed),