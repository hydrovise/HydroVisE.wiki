HyGIS uses **Config** file for deployment, module interactions, and metadata. Information on this page will help a potential user build their own application using HyGIS by creating a **Config** file.

As mentioned in [**Architecture and Workflow**](https://github.com/njadid/HyGIS/wiki/Architecture-and-Workflow/?target=_blank), control elements are generated dynamically depending on the **Config** file. Therefore, in this page we will first review the **static** components. Thereafter, dynamic components and extension modules are described.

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
Each object is described by its name and relevant element in GUI in the table below.

<table>
  <tr>
    <th colspan="3"><img src="images\outline_w_numbers.png"><br></th>
  </tr>
    <tr>
      <th>ID</th>
      <th>Description</th>
      <th></th>
    </tr>
    <tr>
      <td>page</td>
      <td>-</td>
      <td>Custom page title</td>
    </tr>
    <tr>
      <td>data_part</td>
      <td>1</td>
      <td>Specifies the data organization in data sources</td>
    </tr>
    <tr>
      <td>traces</td>
      <td>7</td>
      <td>Time-series data visualization styles</td>
    </tr>
    <tr>
      <td>modTrace</td>
      <td>7</td>
      <td>Extension module for converting the traces from one unit to another</td>
    </tr>
    <tr>
      <td>horizontalGrid</td>
      <td>7</td>
      <td>Horizontal lines at the time-series plot</td>
    </tr>
    <tr>
      <td>mapMarkers</td>
      <td>6</td>
      <td>Geometry to be shown on the map that contain the time-series</td>
    </tr>
    <tr>
      <td>controls</td>
      <td>3,4</td>
      <td>Control elements for navigating in each dimension of the Data cubes</td>
    </tr>
    <tr>
      <td>plotlyLayout</td>
      <td>7,8</td>
      <td>Time-series plot layout and style</td>
    </tr>
    <tr>
      <td>mapLayers</td>
      <td>11</td>
      <td>Map layers for contextual map inventory</td>
    </tr>
    <tr>
      <td>map</td>
      <td>6</td>
      <td>Leaflet map properties</td>
    </tr>
    <tr>
      <td>customBaseMap</td>
      <td>6</td>
      <td>Custom basemap as an additional layer to be colored with its attributes</td>
    </tr>
    <tr>
      <td>spatialData</td>
      <td>9,16</td>
      <td>Spatio-temporal time-series data sources, timestamps and color palette style</td>
    </tr>
    <tr>
      <td>timeSelectorLayout</td>
      <td>9,10</td>
      <td>Layout for the spatio-temporal data time selector</td>
    </tr>
  </table>

---
## Page
```JSON
"page":{
  "title": "Example HyGIS web-app title"
}
```
<span style="display:block;align:center;"><img src="images/configImages/outline_page_title.png" width="500"></span><br>
