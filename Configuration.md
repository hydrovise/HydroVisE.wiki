[1top]: #
[1configDescr]: #Config-objects-descriptions

HyGIS uses **Config** file for deployment, module interactions, and metadata. Information on this page will help a potential user build their own application using HyGIS by creating a **Config** file.

As mentioned in [**Architecture and Workflow**](https://github.com/njadid/HyGIS/wiki/Architecture-and-Workflow/?target=_blank), control elements are generated dynamically depending on the **Config** file. Therefore, in this page we will first review the **static** components. Thereafter, dynamic components and extension modules are described.
___
## Config file structure
Config file is a nested JSON object structured based on HyGIS components. Parent objects in **Config** file are shown below:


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

---

## page

```JSON
"page":{
  "title": "Example HyGIS web-app title"
}
```
<span style="display:block;align:center;"><img src="images/configImages/outline_page_title.png" width="500"></span><br>
[<img src="images/top.png" width="30px">][1link]

## data_part

```JSON
"page":{
  "title": "Example HyGIS web-app title"
}
```
<span style="display:block;align:center;"><img src="images/configImages/outline_page_title.png" width="500"></span><br>
[Back to Table 1][#Config-objects-descriptions]
