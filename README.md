{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": {
    "name": "dataset"
  },
  "width": 270,
  "height": 440,
  "padding": 0,
  "autosize": "none",
  "transform": [
    {
      "calculate": "0",
      "as": "x"
    },
    {
      "calculate": "(datum['MeasureSort'] - 1) * 74",
      "as": "y"
    },
    {
      "calculate": "269",
      "as": "x2"
    },
    {
      "calculate": "datum.y + 66",
      "as": "y2"
    },
    {
      "calculate": "datum['__selected__'] === 'on' || (datum['__selected__'] !== 'off' && datum['MeasureSort'] === 1)",
      "as": "on"
    }
  ],
  "encoding": {
    "x": {
      "field": "x",
      "type": "quantitative",
      "scale": {
        "domain": [
          0,
          270
        ],
        "nice": false
      },
      "axis": null
    },
    "y": {
      "field": "y",
      "type": "quantitative",
      "scale": {
        "domain": [
          440,
          0
        ],
        "nice": false
      },
      "axis": null
    }
  },
  "layer": [
    {
      "mark": {
        "type": "rect",
        "cornerRadius": 10,
        "cursor": "pointer"
      },
      "encoding": {
        "x2": {
          "field": "x2"
        },
        "y2": {
          "field": "y2"
        },
        "fill": {
          "condition": {
            "test": "datum.on",
            "value": "#D9E2FB"
          },
          "value": "#F1F4FE"
        },
        "stroke": {
          "condition": {
            "test": "datum.on",
            "value": "#2F55C7"
          },
          "value": "#F1F4FE"
        }
      }
    },
    {
      "mark": {
        "type": "text",
        "align": "left",
        "baseline": "top",
        "dx": 14,
        "dy": 15,
        "fontSize": 13,
        "fontWeight": 600,
        "color": "#14193A"
      },
      "encoding": {
        "text": {
          "field": "MeasureName"
        }
      }
    },
    {
      "mark": {
        "type": "text",
        "align": "right",
        "baseline": "top",
        "dx": 255,
        "dy": 10,
        "fontSize": 21,
        "fontWeight": 600
      },
      "encoding": {
        "text": {
          "field": "Tile Value"
        },
        "color": {
          "condition": {
            "test": "datum['Tile Value'] === 'Pending'",
            "value": "#565D7E"
          },
          "value": "#14193A"
        }
      }
    },
    {
      "mark": {
        "type": "text",
        "align": "left",
        "baseline": "top",
        "dx": 14,
        "dy": 41,
        "fontSize": 12,
        "color": "#565D7E",
        "limit": 245
      },
      "encoding": {
        "text": {
          "field": "Tile Detail"
        }
      }
    }
  ],
  "config": {
    "font": "Segoe UI",
    "background": null,
    "view": {
      "stroke": null
    }
  }
}