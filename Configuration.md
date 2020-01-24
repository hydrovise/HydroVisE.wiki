[1top]: #
[1configDescr]: #Config-objects-descriptions

HyGIS uses **Config** file for deployment, module interactions, and metadata. Information on this page will help a potential user build their own application using HyGIS by creating a **Config** file.

As mentioned in [**Architecture and Workflow**](https://github.com/njadid/HyGIS/wiki/Architecture-and-Workflow/?target=_blank), control elements are generated dynamically depending on the **Config** file. Therefore, in this page we will first review the **static** components. Thereafter, dynamic components and extension modules are described.
___
## Config file structure
Config file is a nested JSON object structured based on HyGIS components. Parent objects in **Config** file are shown below:

Notes for users:
- Config file should not have repetitive parent objects.
- It is recommended to use a text editor other for easier creation of config file (e.g. [Notepad++](https://notepad-plus-plus.org/?target=_blank), [Atom](https://atom.io/?target=_blank)).
-

```JSON
{
  "page":{},
  "data_part":{},
  "traces":{},
  "modTraces":{},
  "horizontalGrid":{},
  "mapMarkers":{},
  "controls":{},
  "plotlyLayout":{},
  "mapLayers":{},
  "map":{},
  "customBaseMap":{},
  "spatialData":{},
  "timeSelectorLayout":{},
}
```

## Config Object Summary
<img src="images/outline_w_numbers.png"><br>

<<<<<<< HEAD
Each object is described by its name and relevant element in GUI in the table below.


| ID                 | Description |                                                                              |
|--------------------|-------------|------------------------------------------------------------------------------|
| [page](#page)               | -           | Custom page title                                                            |
| data_part          | 1           | Specifies the data organization in data sources                              |
| traces             | 7           | Time-series data visualization styles                                        |
| modTrace           | 7           | Extension module for converting the traces from one unit to another          |
| horizontalGrid     | 7           | Horizontal lines at the time-series plot                                     |
| mapMarkers         | 6           | Geometry to be shown on the map that contain the time-series                 |
| controls           | 3,4         | Control elements for navigating in each dimension of the Data cubes          |
| plotlyLayout       | 7,8         | Time-series plot layout and style                                            |
| mapLayers          | 11          | Map layers for contextual map inventory                                      |
| map                | 6           | Leaflet map properties                                                       |
| customBaseMap      | 6           | Custom basemap as an additional layer to be colored with its attributes      |
| spatialData        | 9,16        | Spatio-temporal time-series data sources, timestamps and color palette style |
| timeSelectorLayout | 9,10        | Layout for the spatio-temporal data time selector                            |

=======
| Object name                               | Relevant Element ID(s) in GUI | Description                                                                  |
|-------------------------------------------|-------------------------------|------------------------------------------------------------------------------|
| [**page**](#page)                             | -                             | Custom page title                                                            |
| [**data_part**](#data_part)                   | 1                             | Specifies the data organization in data sources                              |
| [**traces**](#traces)                         | 7                             | Time-series data visualization styles                                        |
| [**modTrace**](#modTrace)                     | 7                             | **Extension module** for converting the traces from one unit to another          |
| [**timeSlider**](#timeSlider)                 | 8                             | **Extension module** for navigating on the ensemble members for in time-series plot                                                                             |
| [**horizontalGrid**](#horizontalGrid)         | 7                             | **Extension module** for displaying horizontal lines at the time-series plot                                     |
| [**mapMarkers**](#mapMarkers)                 | 6                             | Geometry to be shown on the map that relates spatial features to time-series data and visualizes the attributes                |
| [**controls**](#controls)                     | 3,4,5                           | Control elements specifying the list of variables in each dimension of the Data cubes and Leaflet basemap         |
| [**plotlyLayout**](#plotlyLayout)             | 7,8                           | Time-series plot layout and style                                            |
| [**mapLayers**](#mapLayers)                   | 11                            | Map layers for contextual map inventory                                      |
| [**map**](#map)                               | 6                             | Leaflet map properties                                                       |
| [**customBaseMap**](#customBaseMap)           | 6                             | Custom basemap as an additional layer to be colored with its attributes      |
| [**spatialData**](#spatialData)               | 9,16                          | **Extension module** for spatio-temporal time-series data sources, timestamps and color palette style |
| [**timeSelectorLayout**](#timeSelectorLayout) | 9,10                          | Layout for the spatio-temporal data time selector                            |
>>>>>>> fa5094e8cd398cb95e90ad608b7e9fa8009b8a11
---

## page

<span style="display:block;align:center;"><img src="images/configImages/outline_page_title.png" width="500"></span>

```JSON
"page":{
  "title": "Example HyGIS web-app title"
}
```
<code>NOTE: <br>
"title" is an element of "page" object which can be referred to as "page.title" </code>


[Back to top][1top]

## data_part


<span style="display:block;align:center;"><img src="images/configImages/outline_page_1.png" width="500"></span>

Control element creator for data selection based on the data partitioning provided in this object. The granulation of the data could be by year, month, day. However, the data organization should follow this granulation. For example, if data correspond to 2016,2017, and 2018, then **data_part** will be as follows:

```JSON
"data_part": {
  "min_val": 2016,
  "max_val": 2018,
  "step": 1,
  "initial": 2016
}
```

_**Object reference:**_

| Tag name | Type | Description |
|---------------|---------|------------------------------------|
| **min_val**   | Integer | Minimum time for time navigation   |
| **max_val** | Integer | Maximum time for time navigation   |
| **step**    | Integer | Increment                          |
| **initial** | Integer | Initial time granulate to be shown |

[Back to top][1top]

## traces

<span style="display:block;align:center;"><img src="images/configImages/outline_page_7.png" width="500"></span>

The **traces** object consists of information on the time-series data. Users can add multiple number of time-series data sources to this object.

```JSON
"traces": {
  "t1": {
    "prod": "mrms_avg",
    "x_name": "dt",
    "y_name": "bmean",
    "modEnabled": 0,
    "dynamic":  0,
    "ensemble": 0,
    "template": {
       "var": [
         "yr",
         "comID"
       ],
      "path_format": "./services/read_noaa_gz.php?path=/noaa_nws/forcings/meta_MRMS{0}/avg/{1}.csv"
    },
    "style": {
      "yaxis": "y1",
      "type": "scattergl",
      "mode": "lines",
      "name": "MRMS(Basin Mean)",
      "line": {
        "color": "#DF5050"
      }
    }
  }
}
```
_**Object reference:**_

Tag name                                       | Type                 | Description
-----------------------------------------------|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**prod**                                       | String               | Product or data source name
**x_name**                                     | String               | Column name in data source to be assigned to x-axis
**y_name**                                     | String               | Column name in data source to be assigned to y-axis
**modEnabled**                                 | Boolean (True,False) | Enables modTraces extension module for converting the provided trace data to another unit using conversion table
**dynamic**                                    | Boolean              | Only default time-series will be shown on the time-series plot and user can add additional time-series from variable control element
**ensemble**                                   | Boolean              | Allows user to select time-series from ensemble of time-series to be visualized
**template**                                   | Object               | Template path for time-series data sources for visualizations - Refer to data sources for more information
**template.var**                               | String Array         | Elements of this array are substituted with the curly brackets in the **path_format** for defining data sources (described next)
**template.path_format**                       | String               | A string for definition of a data source for the time-series. The string can contain curly brackets containing numbers corresponding to element number of **template.var**
**style**                                      | Object               | Plotly plot style - Refer to [Plotly JavaScript reference](https://plot.ly/javascript/#fundamentals?target=_blank) for more detailed information
**style.yaxis**                                | String               | Multiple Y axes for showing different variables at a given location with different y-axes
**style.type**, **style.mode**, **style.line** | String               | Refer to [Plotly JavaScript plot reference](https://plot.ly/javascript/#fundamentals?target=_blank) for more plot types. For example, style.mode = "marker" will show data points as markers.
**style.line.color**                           | String               | Hex color for the time-series.

[Back to top][1top]


## modTraces

<span style="display:block;align:center;"><img src="images/configImages/outline_page_7.png" width="500"></span>

Extension module for converting the original time-series to other units. This module uses a plugin for converting a quantity to another unit. For example, this module converts streamflow at a given streamflow gauge to stage using rating curve information given as a link to data source.


_**Object reference:**_

```JSON
"modTrace": {
  "modJS": "./applications/plugin/modQ2S.js",
  "modMethod": "Q2Stage",
  "modEvnt": "evntQ2Stage",
  "default": "flw",
  "mod": {
    "default": {
      "button": "Discharge",
      "pltPath": "yaxis.title",
      "val": "Q (m3/s)"
    },
    "derived": {
      "button": "Stage",
      "pltPath": "yaxis.title",
      "val": "Stage (ft)"
    }
  }
}
```

Tag Name                | Type   | Description                                                                                                                                                   
-------------------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------
**modJS**               | String | Extension module JavaScript source                                                                                                                            
**modMethod**           | String | The JS function to be used for conversion that has mathematical functions for regressions between original variable and converted variable                    
**modEvnt**             | String | A function inside **modJS**-defined function that configures plot titles, [horizontalGrid](#horizontalGrid) and shows converted data on the time-series plot.
**default**             | String | Header name for conversion table (CSV) to be used in conversion                                                                                               
**mod.default**         | Object | Module properties                                                                                                                                             
**mod.default.button**  | String | Changes the default button highlight in time-series plot for conversions                                                                                      
**mod.default.pltPath** | String | Pointer to plot object's y-axis title to be modified with the provided **mod.val**                                                                            
**mod.default.val**     | String | String to be substituted in time-series plot Y-axis after conversion                                                                                          
**mod.derived**         | Object | Module properties                                                                                                                                             
**mod.derived.button**  | String | Highlights the button that is in use as the current unit for the time-series plot                                                                             
**mod.derived.pltPath** | String | Pointer to plot object's y-axis title to be modified with the provided **mod.val**                                                                            
**mod.derived.val**     | String | Pointer to plot object's y-axis title to be modified with the provided **mod.val**                                                                            

[Back to top][1top]


## horizontalGrid

<span style="display:block;align:center;"><img src="images/configImages/outline_page_7.png" width="500"></span>

**horizontalGrid** is an extension module for time-series visualizations that allows user to plot horizontal lines such as thresholds with specified value. Multiple number of lines could be defined using a data source.

```json
"horizontalGrid": {
"filename": "./data/sig_stage_flow_usgs.csv",
"comID": "usgs_id",
"unit_convert": 0.0283168,
"style": {
  "type": "line",
  "xref": "paper",
  "x0": 0,
  "x1": 1,
  "yref": "y",
  "y0": 0,
  "y1": 0,
  "line": {
    "color": "gray",
    "width": 0.75
  }
},
"lines": {
  "flw_action": {
    "color": "#ffff00"
  },
  "flw_flood": {
    "color": "#f89500"
  },
  "flw_moderate": {
    "color": "#ff0000"
  },
  "flw_major": {
    "color": "#d836ff"
  }
}
}
```

_**Object reference:**_

Tag Name  | Type   | Description  
--|---|--
**filename**  | String |  Path to the data
**comID** | String   |  Common Identifier (comID) string for selecting spatial location.  
**unit_convert**  | float  |  Conversion multiplier for provided data
**style**  | Object  | Plotly annotation style object. Refer to [Plotly JavaScript Annotations Reference](https://plot.ly/javascript/text-and-annotations/?target=_blank)
**lines**  |  Object | Object containing the header column names existing in **filename** for plotting horizontal lines in time-series plot
**lines._headerName_.color**  | String  | Hex color for each horizontal line

[Back to top][1top]

## timeSlider

<span style="display:block;align:center;"><img src="images/configImages/outline_page_8.png" width="500"></span>

**timeSlider** is a control element that allows user to select ensemble members using a slider that can be configured to identify the corresponding time-series data and plotting it on the time-series plot canvas [**_8_**]. An example **timeSlider** object within **Config** file is shown below. Reference table describes each element in this object

```JSON
"timeSlider": {
  "min": 0,
  "max": 119,
  "step": 1,
  "value": 0,
  "label": {
    "arguments": "v",
    "body": "return 'Lead time:' + String(v) + 'hrs'"
  }
}
```


_**Object reference:**_

Tag Name  | Type   | Description  
--|---|--
**min**  | Integer |  Lower bound for value range of the time slider
**max** | Integer   |  Upper bound for value range of the time slider
**step**  | Integer  |  Step at which the slider values change
**value**  | Integer  | The number corresponding to the first member of the ensemble time-series
**label.arguments**  |  String | Corresponds to the value from sliding event
**label.body**  | String  | A custom string shown for identifying the selected time-series member from the ensemble   

[Back to top][1top]


## mapMarkers

<span style="display:block;align:center;"><img src="images/configImages/outline_page_6.png" width="500"></span>
Geometry to be shown on the map that relates the spatial features in this geometry to time-series data. **mapMarkers** could also be colorcoded using **markerAttrs** information provided in this object.

<code>NOTE: **mapMarker** should be named with **comID** name to be related with time-series data.</code>
```JSON
"mapMarkers": {
  "fnPath": "lid_usgs.geojson",
  "comIDName": "usgs_id",
  "geomType":"point",
  "markerAttrs": {
    "template": {
      "var": [],
      "path_format": "./data/noaa_nws/metric_retro.csv"
    },
    "comID": "comid"
  },
  "onEachFeature":{
    "click": "clickFeature"
  },
  "plotTitle": {
    "template": {
      "var": ["usgs_name","area"],
      "format": "{0}<br>Area: {1} km<sup>2</sup>"
    }
  },
  "tooltip": {
    "template": {
      "var": [
        "usgs_id",
        "area"
      ],
      "format": "USGS id: {0}<br>Area:{1} km<sup>2</sup>"
    },
    "format": "",
    "propertires": [
      "usgs_id",
      "area",
      "metric"
    ]
  },
  "additionalShapes":{
    "template": {
      "var": ["comID"],
      "format": "./services/get_boundary.php?id={0}"
    }
  }
}
```

_**Object reference:**_

Tag Name  | Type   | Description  
--|---|--
**fnPath**  | String  |  Path pointing to the geometry file
**comIDName**  | String  |  Header column name of the features in the geometry file specifying the spatial common ID
**geometryType**  |  String |  Geometry type could be a point, polygon or line
**markerAttrs**  | String  |  A CSV file containing attributes of interest to be color-coded with or shown in tooltip when hovering on the features
**markerAttrs.template**  | Object  | An object containing the template for path generator
**markerAttrs.template.var**  | String Array  | An array to be used for substituting the values in **path_format** for defining the data source containing the attributes
**markerAttrs.comID**  |  String |  Column name that correspond to comID
**onEachFeature.click**  | String  |  String name of the function to be executed on the click event at each geometry feature defined in **mapMarkers**
**plotTitle.template**  | Object  | An object that defines the text to be shown in tooltip when hovering on the features. Variables correspond to the column names inside **markerAttrs**
**tooltip**  | Object  | Tooltip object properties to be shown on hovering on the geometry features provided by **mapMarkers**
**additionalShapes**  | Object  |  Additional geometry that are shown after clicking event on the geometry features

[Back to top][1top]

## controls

<span style="display:block;align:center;"><img src="images/configImages/outline_page_345.png" width="500"></span>

**controls** is an object that specifies the properties of the drop-down menu for elements 3,4, and 5 and color palette for map marker attributes (**markerAttrs**).
```JSON
"controls": {
  "markerAttrs": {
    "kge": {
      "var_id": "kge",
      "var_name": "KGE",
      "onEvent": "selectMetric",
      "selected": 1,
      "range": [-0.1, 1],
      "colorPalette": ["#fafa6e", "#ff1700"],
      "nBins": 9,
      "method": "quantiles"
    },
    "corr": {
      "var_id": "corr",
      "var_name": "Correlation",
      "onEvent": "selectMetric",
      "selected": 0,
      "range" :[-2, 2],
      "colorPalette": ["#fafa6e", "#2A4858"],
      "nBins": 8,
      "method": "equidistant"
    }
  },
  "prod": {
    "v1": {
      "var_id": "nwm_mrms",
      "var_name": "NWM (MRMS)",
      "onEvent": "select_sim_type",
      "selected": 1
    },
    "v2": {
      "var_id": "hlm_mrms",
      "var_name": "HLM (MRMS)",
      "onEvent": "select_sim_type",
      "selected": 0
    }
  },
  "baseMapType": {
    "v1": {
      "var_id": "light_all",
      "var_name": "Light",
      "onEvent": "basemap_changer",
      "selected": 1
    }
  }
}
```

_**Object reference:**_

Tag Name  | Type   | Description  
--|---|--
**markerAttrs**  | Object  |  Object containing list of attribute objects that with their properties
**markerAttrs._kge_.var_id**  | String  | Attribute ID same as the column name in **markerAttrs** file
**markerAttrs._kge_.var_name**  | String  |  Attribute name same as the column name in **markerAttrs** file
**markerAttrs._kge_.onEvent**  | String  |  Name of the function to be used in the control element which executes a chain of actions for colorcoding the **mapMarkers**
**markerAttrs._kge_.selected** | Boolean  |  Default attribute to be used for color-coding the **mapMarkers** when page loaded first timestamp
**markerAttrs._kge_.range**   | Numeric Array  | Numeric Array specifying the lower and the upper bounds of **markerAttrs** data for color-coding
**markerAttrs._kge_.colorPalette** | String Array  |  An array that specifies the Hex color for each bin of color palette **_[16]_**. This could be a two-element array for which the colors will be interpolated
**markerAttrs._kge_.nBins** | Integer  |  Specifies the number of color bins for colorPallete **_[14]_**
**markerAttrs._kge_.method**  | String  |  Method for Color-coding and **colorPalette** generation. Refer to [chroma.js](https://gka.github.io/chroma.js/?target=_blank) library for more information on other methods
**prod**  | Object  |  An object that contains time-series product names
**prod._v1_.var_id**  | String  |  Variable ID for selecting the **markerAttrs** or time-series
**prod._v1_.var_name**  | String  |  Name to be shown in the dropdown list
**prod._v1_.onEvent** | String  |  Name of the function to be used on selecting the item from dropdown list of variables
**prod._v1_.selected**  |  Boolean |  Default variable to be used for color-coding **mapMarkers** when page is loaded
**baseMapType**  | Object  |  An object that contains the list of basemap ID's that are defined in **map** object in **Config**. A [reference](https://leaflet-extras.github.io/leaflet-providers/preview/?target=_blank) for multiple basemaps


[Back to top][1top]

## plotlyLayout

<span style="display:block;align:center;"><img src="images/configImages/outline_page_78.png" width="500"></span>

**plotlyLayout** defines the size and other styles of the time-series plot.

```JSON  
"plotlyLayout": {
    "margin": {
      "l": 80,
      "r": 80,
      "b": 70,
      "t": 50,
      "pad": 1
    },
    "titlefont": {
      "size": 16,
      "color": "black"
    },
    "legend": {
      "x": 0,
      "y": 1,
      "traceorder": "normal",
      "font": {
        "size": 14,
        "color": "#000"
      },
      "bgcolor": "rgba(255,255,255,0.90)",
      "bordercolor": "#000000",
      "borderwidth": 1,
      "orientation": "h"
    },
    "xaxis": {
      "titlefont": {
        "size": 18,
        "color": "#1c1c1c"
      },
      "tickfont": {
        "size": 18,
        "color": "black"
      },
      "type": "date"
    },
    "yaxis": {
      "title": "Q (m3/s)",
      "titlefont": {
        "size": 18,
        "color": "#1c1c1c"
      },
      "tickfont": {
        "size": 18,
        "color": "black"
      },
      "autorange": true,
      "rangemode": "tozero",
      "hoverformat": ".1f"
    },
    "plot_bgcolor": "#fff",
    "paper_bgcolor": "#eee",
    "hovermode": "closest",
    "updatemenus": [
      {
        "buttons": [],
        "direction": "left",
        "pad": {
          "r": 10,
          "t": 10
        },
        "showactive": true,
        "type": "buttons",
        "x": 0,
        "xanchor": "left",
        "y": 1.15,
        "yanchor": "top"
      }
    ],
    "initMD": "-04-01 00:00:00",
    "finalMD": "-12-01 00:00:00"
  }
  ```

_**Object reference:**_

Tag Name  | Type  |  Description
--|---|--
**margin**  | Object  |  Size and margin of the time-series plot. _l_:left,_r_:right,_b_:bottom,_t_:top and padding (_pad_)
**titleFont**  | Object  |  Plot title size and colors
**legend** | Object  |  Properties of the time-series legend
**xaxis**  |  Object |  Properties of X-Axis
**yaxis**  |  Object |  Properties of Y-Axis
**updatemenus**  | Object  |  Location of the buttons for unit conversion using [**modJS**](#modJS)
**initMD**  | String  |  Initial month-day-hour or lower bound of the date range of X-Axis. Year is added by selecting the year from control element # 1  
**finalMD**  | String  |  Maximum _month-day-hour_ or upper bound of the date range of Y-Axis. Year is added by selecting the year from control element # 1

[Back to top][1top]

## mapLayers


<span style="display:block;align:center;"><img src="images/configImages/outline_page_11.png" width="500"></span>

This is the configuration object for contextual map layers in the map inventory. **Contextual Map Inventory** is a control element that contains a list of predefined GIS layers. Also, users can upload their GIS layers, supported by HyGIS, using this control element. Refer to [Supported Data Types](https://github.com/njadid/HyGIS/wiki/Supported-data-types) for data requirements.


```JSON
"mapLayers": {
  "ifc_rvr.geojson": {
    "fnPath": "data/staticLayers/kmls/ifc_rvr.geojson.gz",
    "fn": "ifc_rvr.geojson",
    "var_name": "IFC Bridge Sensor",
    "onEvent": "toggLyrStd",
    "selected": false
  }
}
```
<<<<<<< HEAD
<span style="display:block;align:center;"><img src="images/configImages/outline_page_title.png" width="500"></span><br>
[Back to Table 1][#Config-objects-descriptions]
=======

_**Object reference:**_

Tag Name  | Type  |  Description
--|---|--
_**ifc_rvr.geojson**_  |  String | Object identifier for Leaflet mapLayers  
**fnPath**  | String  | File path
**fn** | String  | File name
**var_name**  | String  |  Name of the item in the contextual map layers
**onEvent**  | String  |  Name of the event to be triggered when clicked on the check box
**selected**  |  Boolean |  Show/hide the layer on the map when page loaded by default

[Back to top][1top]

## map

Defines the leaflet map properties

```json
"map": {
  "center": [
    41.9472,
    -93.5403
  ],
  "defaultZoom": 8,
  "maxZoom": 15,
  "basemapList": {
    "default": {
      "id": "light_all",
      "url": "http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png",
      "attribution": "&copy; <a href=\"http://www.openstreetmap.org/copyright\">OpenStreetMap</a> contributors, &copy; <a href=\"https://carto.com/attributions\">CARTO</a>",
      "subdomains": "abcd"
    }
  }
}
```

_**Object reference:**_

Tag Name  | Type  |  Description
--|---|--
**center**  | Numeric Array  | An array of **[latitude, longitude]** for specifying center of the spatial domain of interest
**defaultZoom**  |  Integer |  Default Zoom level when page is loaded
**basemaplist**  | Object  | An object containing desired basemaps in the HyGIS - For more basemaps refer to [Leaflet basemap page](https://leaflet-extras.github.io/leaflet-providers/preview/)
**basemapList._default_**  | Object  |  An object containing Leaflet basmeap properties
**basemapList._default_.id**  | String  |  ID for internal recognition of the basemap and basemap selector control element  
**basemapList._default_.url**  | String  |  The data source for the basemap PNG tile maps
**basemapList._default_.attribution**  | String  |  HTML element for basemap source credit
**basemapList._default_.subdomain**  |  String | Letters as variables to be dynamically substituted in the **basemapList._default_.url** template URL

[Back to top][1top]

## customBaseMap

Custom geometry to be shown on the map as a basemap. Visual properties of this geometry can be customized.  
```json
"customBaseMap": {
    "url": "ifc_net3_simp.geojson",
    "colors": {
      "3": "#00e4ff",
      "4": "#00c5ff",
      "5": "#00acff",
      "6": "#018eff",
      "7": "#007dff",
      "8": "#007bff",
      "9": "#0055ff",
      "10": "#000000",
      "11": "#321321"
    },
    "name" : "River Network",
    "propoertyName": "h_order"
  }
  ```

  _**Object reference:**_

  Tag Name  | Type  |  Description
  --|---|--
**url**  | String  | Data source
**colors**  | String Array  | Array of Hex color codes for each attribute level
**Name**  | String | Name of the layer in contextual map layer control element **_[11]_**
**propertyName**  | String  |  Property name for which color-coding should apply.

[Back to top][1top]


## spatialData

<span style="display:block;align:center;"><img src="images/configImages/outline_page_910.png" width="500"></span>

Configurations for visualizing spatio-temporal data. Multiple variables are tabulated in as **_[10]_** a separate time-selection plot in **_[9]_**.

```JSON
"spatialData": {
  "ET": {
    "fnPath": "spatialData/2016/et",
    "extension":".tif",
    "name": "PM ET",
    "timestamps": {
      "fnPath": "spatialData/timestamps.json",
      "extension": "json"
    },
    "style":{
      "nBins": 8,
      "method": "equidistant",
      "range" :[0, 0.8],
      "colorPalette":["#ffffff", "#e2ebde", "#c5d7be", "#a8c39e", "#8bb07f", "#6f9d62", "#528a44", "#327726", "#006400"]
    }
  }
}
```

_**Object reference:**_

Tag Name  | Type  |  Description
--|---|--
**fnPath**  | String  | Folder containing the spatio-temporal data named with unix timestamp
**extension**  | String  |  File extension
**name**  | String  | Variable name to be shown in color palette and contextual map layer inventory   
**timestamps.fnPath**  | String  |  File path for the timestamps of spatial data
**timestamps.extension**  | String  | Timestamp file extension
**Style.nBins**  | Integer  |  Number of bins for color palette **_[16]_**
**Style.method**  | String  | Method for creating color palette. Refer to [chroma.js](https://gka.github.io/chroma.js/?target=_blank) library for more information on other methods
**style.range**   | Numeric Array  | Numeric Array specifying the lower and the upper bounds of **markerAttrs** data for color-coding
**markerAttrs.colorPalette** | String Array  |  An array that specifies the Hex color for each bin of color palette **_[16]_**.

[Back to top][1top]

## timeSelectorLayout

Layout and style of the timestamps plot for selecting multi-variate spatio-temporal data using control elements _**[9],[10]**_.

```JSON
"timeSelectorLayout":{
  "margin": {
    "l": 100,
    "r":80,
    "b": 30,
    "t": 10,
    "pad": 0
  },
  "yaxis": {
    "fixedrange":true,
    "visible": false,
    "autorange": true
  },
  "xaxis": {
    "type": "date"
  },
  "autosize": true,
  "paper_bgcolor": "#ccc"
}
```


_**Object reference:**_

Tag Name  | Type  |  Description
--|---|--
**margin**  | Object  | Specifies the margin of the spatio-temporal data selector _**[9,10]**_   
**yaxis.fixedrange**  | Boolean | Fixes the range for Y-axis
**yaxis.visible**  | Boolean  | show/hide the Y-axis label  
**yaxis.autorange**  | Boolean  | Adapts the y-axis range to available data range  
**xaxis.type**  | String  |  Type of the x-axis. Refer to [Plotly JavaScript reference](https://plot.ly/javascript/#fundamentals?target=_blank) for more detailed information
**autozie**  | Boolean  |  Automatically scales the axes to fit the data to the plot
**paper_bgcolor**  | String  |  Hex color for the time selector plot's background color


[Back to top][1top]
>>>>>>> fa5094e8cd398cb95e90ad608b7e9fa8009b8a11
