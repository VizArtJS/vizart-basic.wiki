
General options for basic charts:
* [General](#general-options-for-basic-charts)
* [Bar](./bar)
* [Area](./area)
* [Line](./line)
* [Row](./row)
* [Corona](./corona)
* [Scatter](./scatter)
* [Pie](./pie)

Stacked:
* [General](#general-options-for-stacked-charts)
* [Stacked Bar](./stacked-bar)
* [Stacked Area](./stacked-area)
* [Stream](./stream)
* [Multi Line](./multi-line)
* [Corona](./corona)

# General options for basic charts
```
{
    color: DefaultSequentialColor,
    chart: {
        margin: {
            left: 60,
            bottom: 50,
            right: 10,
            top: 20
        }
    },
    ordering: {
        accessor: null,
        direction: 'asc'
    },

    xAxis: {
        allowDecimals: false,
        scale: null,
        ticks: 0,
        tickFormat: null,
        max: null,
        min: null,
        labelAngle: 0,

        title: {
            text: '',
            style: ''
        }
    },

    yAxis: [
        {
            allowDecimals: false,
            scale: null,
            max: null,
            min: null,
            ticks: 0,
            tier: 6,
            title: {
                text: '',
                style: ''
            }
        }
    ],

    data: {
        x: {
            accessor: null,
            type:  FieldType.NUMBER,
            formatter: null,
        },
        y: [
            {
                accessor: null,
                type:  FieldType.NUMBER,
                formatter:  null,
                yAxis: 0,
                tooltip: {
                    valueSuffix: null
                }
            }
        ]
    }

```