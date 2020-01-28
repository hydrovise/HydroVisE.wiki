This tutorial shows an example of basic HyGIS configuration and deployment given in **example1** folder in [**HyGIS GitHub repository**](https://github.com/njadid/HyGIS). In this example tutorial, we assume that user has Google Chrome and wants to deploy HyGIS for visualizing their data on web-browser.

The objective of this tutorial is to describe a HyGIS data organization, configuration, and deployment. First, we need a web-server.

Install web server for chrome
---

For this example, we use **Chrome web-server extension** that can be installed from [here](https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb?hl=en).

Click on **Add to Chrome**

![web-server installation step 1](images/2020/01/web-server-installation-step-1.png)

Click on **Add app**

![web-server installation step 2](images/2020/01/web-server-installation-step-2.png)

If you open this extension, a window will be shown as below. Choose the folder that you want to extract HyGIS zip folder.

![Web-server for chrome](images/2020/01/web-server-for-chrome.png)



Example HyGIS configuration and deployment
---

Let's download HyGIS code and unzip the zip file content to web-server's root location.
![Access and download HyGIS from GitHub](images/quick-setup/download.gif)



Let us start from an example hydrologic model simulation and performance evaluations. For this example, we have selected Turkey River watershed located in North-East of the state of Iowa. There are 7 USGS streamflow gauges inside this basin.

| <span style="display:block;align:center;"><img src="images/tutorial1/basin.png" width="500"></span> |
|:--:|
| **Domain of interest:** Turkey River basin - Blue dots show the locations of USGS streamflow observations in this basin. River network is shown as light blue lines with different size that correspond to horton order. |

Let's assume that user is interested in visualizing the streamflow data corresponding to each location shown in figure above. These locations are specified by **mapMarkers** in **HyGIS** config file. **mapMarkers** is a **geoJSON** file that contains geographic location of the map markers along with CRS (Coordinate Reference System) that defines the georeference of the features inside the geometry collection.

```json
{
  "type": "FeatureCollection",
  "name": "mapMarkers",
  "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },
  "features": [
    { "type": "Feature", "properties": { "lid": 399598, "usgs_id": "05412340", "usgs_name": "Volga River at Fayette (05412340)", "area": 336.6987, "lat": 42.844139, "lon": -91.818167 }, "geometry": { "type": "Point", "coordinates": [ -91.81817, 42.84414 ] } },
    { "type": "Feature", "properties": { "lid": 399711, "usgs_id": "05412400", "usgs_name": "Volga River at Littleport (05412400)", "area": 909.08649, "lat": 42.753875, "lon": -91.369025 }, "geometry": { "type": "Point", "coordinates": [ -91.36902, 42.75388 ] } },
    { "type": "Feature", "properties": { "lid": 418967, "usgs_id": "05411900", "usgs_name": "Otter Creek at Elgin (05411900)", "area": 0.0, "lat": 42.952512, "lon": -91.643016 }, "geometry": { "type": "Point", "coordinates": [ -91.64302, 42.95251 ] } },
    { "type": "Feature", "properties": { "lid": 483619, "usgs_id": "05411600", "usgs_name": "Turkey River at Spillville (05411600)", "area": 458.42823, "lat": 43.207278, "lon": -91.950333 }, "geometry": { "type": "Point", "coordinates": [ -91.95033, 43.20728 ] } },
    { "type": "Feature", "properties": { "lid": 434365, "usgs_id": "05411850", "usgs_name": "Turkey River near Eldorado (EDRI4-05411850)", "area": 1667.95356, "lat": 43.054188, "lon": -91.809098 }, "geometry": { "type": "Point", "coordinates": [ -91.8091, 43.05419 ] } },
    { "type": "Feature", "properties": { "lid": 434478, "usgs_id": "05412020", "usgs_name": "Turkey River above French Hollow Cr at Elkader (EKDI4-05412020)", "area": 2359.48089, "lat": 42.843485, "lon": -91.401277 }, "geometry": { "type": "Point", "coordinates": [ -91.40128, 42.84349 ] } },
    { "type": "Feature", "properties": { "lid": 434514, "usgs_id": "05412500", "usgs_name": "Turkey River at Garber (GRBI4-05412500)", "area": 4032.61443, "lat": 42.739988, "lon": -91.261799 }, "geometry": { "type": "Point", "coordinates": [ -91.2618, 42.73999 ] } }
  ]
}
```

A user could be interested in visualizing multiple time-series associated with each location for multiple years. Data organization could look like below:

![Example Folder Structure](images/2020/01/example-folder-structure.png)

Folders and subfolders are organized with **year**, **variable name** and **comID**.
In this example, file names are **comID**'s that relate the spatial location to data. The **comID** name correspond to **lid** inside **mapMarkers** geoJSON file.

<code>timeseries/**year**/**var_name**/**comID**.csv</code>

In this example streamflow timeseries data are provided with CSV files

```CSV
dt,Q
2016-01-01 00:00:00,5.295
2016-01-01 00:15:00,5.295
2016-01-01 00:30:00,5.210
2016-01-01 00:45:00,5.210
.
.
.
2016-12-31 23:45:00,6.350
```
First column **dt** corresponds  to <code>**datetime**</code> with <code>YYYY-MM-DD HH:mm:SS</code>.

Second column corresponds to **variable name** same as folder name shown in folder structure <code>**Q**</code>.

Let's call our config filename as **"testconfig.json"** and put it in the **example** folder on the web-server.



```json
{
  "page":{
    "title": "HyGIS - Tutorial 1"
  },
  "map": {
    "center": [
      43.041,
      -91.57
    ],
    "defaultZoom": 10,
    "maxZoom": 15,
    "basemapList": {
      "default": {
        "id": "light_all",
        "url": "http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png",
        "attribution": "&copy; <a href=\"http://www.openstreetmap.org/copyright\">OpenStreetMap</a> contributors, &copy; <a href=\"https://carto.com/attributions\">CARTO</a>",
        "subdomains": "abcd"
      }
    },
	"geoSearch": true
  },
  "data_part": {
    "min_val": 2016,
    "max_val": 2017,
    "step": 1,
    "initial": 2016
  },
  "traces": {
    "t1": {
      "prod": "Q",
      "x_name": "dt",
      "y_name": "Q",
      "modEnabled": 0,
      "dynamic": 0,
      "ensemble": 0,
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "example/timeseries/{0}/Q/{1}.csv"
      },
      "style": {
        "type": "scattergl",
        "mode": "lines",
        "name": "USGS",
        "line": {
          "width": 2,
          "color": "black"
        }
      }
    },
    "t2": {
      "prod": "Q_ol",
      "x_name": "dt",
      "y_name": "Q",
      "modEnabled": 0,
      "dynamic":  0,
      "ensemble": 0,
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "example/timeseries/{0}/Q_ol/{1}.csv"
      },
      "style": {
        "type": "scattergl",
        "mode": "lines",
        "name": "Open Loop",
        "line": {
          "color": "blue"
        }
      }
    }
  },
  "mapMarkers": {
    "fnPath": "example/vectors/mapMarkers.geojson",
    "comIDName": "lid",
    "geomType":"point",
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
          "usgs_name",
          "area",
		  "metricName",
		  "metric"
        ],
        "format": "<b>USGS Name:</b><br> {0}<br><b>Area: </b>{1} km<sup>2</sup>"
      },
      "format": "",
      "propertires": [
        "usgs_id",
        "area"
      ]
    }
  },
  "controls": {
    "baseMapType": {
      "v1": {
        "var_id": "light_all",
        "var_name": "Light",
        "onEvent": "basemap_changer",
        "selected": 1
      }
    }
  },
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
    "finalMD": "-11-01 00:00:00",
	"displayModeBar": true
  },
  "mapLayers": {
    "IACounties.geojson": {
      "fnPath": "example/vectors/mapLayers/IACounties.geojson",
      "fn": "IACounties.geojson",
      "var_name": "IA Counties",
      "onEvent": "toggLyrStd",
      "selected": false
    }
  },
  "customBaseMap": {
    "url": "example/vectors/customBaseMap.geojson.gz",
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
    "propoertyName": "h_order",
    "name" : "River Network"
  }
}
```

Try it yourself!

Here is what the final HyGIS instance looks like:

![Tutorial 1 animation](images/tutorial1/tutorial1.gif)

Now let's say we have values that we can use for color-coding the markers and navigating over these values. For example, these values could be the Hydrologic model performance metrices.

We can enable control elements for navigating over marker attributes (metrices) and variables (simulation types) by adding two objects (described in [Configuration](https://github.com/njadid/HyGIS/wiki/Configuration)). We also need to add **markerAttributes** to **mapMarkers** object in the **config** file.

Add control elements using this addition to **controls** in config file.
```json
"controls":{
  "markerAttrs": {
      "kge": {
        "var_id": "kge",
        "var_name": "KGE",
        "onEvent": "selectMetric",
        "selected": 1,
        "colorPalette": ["#ffffcc","#ffeda0","#fed976","#feb24c","#fd8d3c","#fc4e2a","#e31a1c","#bd0026","#800026"],
        "nBins": 11,
        "method": "equidistant",
        "range": [-0.1, 1]
      },
      "correlationcoefficient": {
        "var_id": "correlationcoefficient",
        "var_name": "Correlation",
        "onEvent": "selectMetric",
        "selected": 0,
        "colorPalette": ["#003a00", "#20600a", "#438815", "#6cb23e", "#99dc6c", "#fbb9e8", "#f67bcd", "#dd439b", "#af1d6b", "#7a0040"],
        "nBins": 10,
        "method": "equidistant",
        "range" :[-1, 1],
		"decimals": 2
      }
    },
    "prod":{
      "Q_ol": {
        "var_id": "Q_ol",
        "var_name": "Open loop",
        "onEvent": "select_sim_type",
        "selected": 1
      }
    }
}
```

Define metrices/attributes for color-coding. We have only one product (**prod**) that has associated marker attributes. Therefore, here is an addition to **controls** object.
```json
"prod":{
  "Q_ol": {
        "var_id": "Q_ol",
        "var_name": "Open loop",
        "onEvent": "select_sim_type",
        "selected": 1
      }  
}
```
Finally, we add a object to **mapMarkers** to define the file path for the Marker Attributes, in this case, metrices for performance evaluations. A CSV file is provided to the config:

```csv
year,prod,agreementindex,bias,correlationcoefficient,covariance,decomposed_mse,kge,log_p,mae,mse,nashsutcliffe,pbias,rmse,rrmse,rsquared,rsr,volume_error,lid,USGS_id,USGS_name,Area,Slope,t_trav,lat,lon,ifis_id,num_up_gag,nRMSE,nMAE,timing,norm_bias,ppd,peak_qsim,qsim_vol,qobs_vol,pt_change_vol
2016,Q_ol,0.708,-0.775,0.633,5.596,9.957,0.387,-46.976,2.119,9.957,0.358,23.577,3.156,0.960,0.401,0.801,0.236,399598.000,5412340.000,Volga River at Fayette (05412340),336.699,0.055,14.230,42.844,-91.818,524.000,1.000,0.009,0.006,0.000,0.197,-0.512,22.512,55543025.208,44939884.644,23.594
2016,Q_ol,0.933,-1.228,0.877,221.261,64.096,0.832,-24.786,4.346,64.096,0.735,10.594,8.006,0.691,0.769,0.515,0.106,399711.000,5412400.000,Volga River at Littleport (05412400),909.086,0.148,38.310,42.754,-91.369,525.000,1.000,0.009,0.005,2.000,0.079,0.050,261.434,285796182.012,258492310.065,10.563
2017,Q_ol,0.945,-1.441,0.896,895.246,210.815,0.856,-47.213,6.781,210.815,0.795,9.549,14.519,0.962,0.803,0.453,0.095,399711.000,5412400.000,Volga River at Littleport (05412400),909.086,0.148,38.310,42.754,-91.369,525.000,1.000,0.016,0.007,2.000,0.045,-0.203,440.152,382185550.939,349262784.297,9.426
2016,Q_ol,0.919,3.555,0.919,380.191,135.273,0.578,-42.538,5.331,135.273,0.773,-27.885,11.631,0.912,0.845,0.476,-0.279,483619.000,5411600.000,Turkey River at Spillville (05411600),458.428,0.067,22.500,43.207,-91.950,523.000,1.000,0.025,0.012,0.000,-0.146,-0.379,267.143,212764703.464,293056351.154,-27.398
2017,Q_ol,0.731,-1.502,0.591,18.389,27.704,0.511,-45.199,3.365,27.704,0.112,26.852,5.263,0.941,0.349,0.942,0.269,483619.000,5411600.000,Turkey River at Spillville (05411600),458.428,0.067,22.500,43.207,-91.950,523.000,1.000,0.011,0.007,0.000,0.269,-0.238,42.526,164004602.933,129504156.193,26.640
2016,Q_ol,0.829,12.947,0.869,2497.039,2110.578,0.436,-52.110,21.814,2110.578,0.610,-28.515,45.941,1.012,0.755,0.625,-0.285,434365.000,5411850.000,Turkey River near Eldorado (EDRI4-05411850),1667.954,0.080,43.980,43.054,-91.809,587.000,2.000,0.028,0.013,1.000,-0.176,-0.531,419.972,726149444.623,1026608576.930,-29.267
2017,Q_ol,0.803,-3.365,0.682,406.262,401.138,0.631,-35.353,12.680,401.138,0.409,13.942,20.028,0.830,0.465,0.768,0.139,434365.000,5411850.000,Turkey River near Eldorado (EDRI4-05411850),1667.954,0.080,43.980,43.054,-91.809,587.000,2.000,0.012,0.008,2.000,0.129,-0.240,174.843,631234976.930,552716338.447,14.206
2016,Q_ol,0.876,13.123,0.872,3656.767,2100.688,0.555,-32.018,20.276,2100.688,0.680,-22.580,45.833,0.789,0.761,0.566,-0.226,434478.000,5412020.000,Turkey River above French Hollow Cr at Elkader (EKDI4-05412020),2359.481,0.116,70.140,42.843,-91.401,588.000,4.000,0.019,0.009,2.000,-0.162,-0.211,580.692,1041861842.626,1354163778.236,-23.062
2017,Q_ol,0.755,-3.309,0.616,504.496,660.906,0.577,-27.520,15.727,660.906,0.314,9.389,25.708,0.729,0.380,0.828,0.094,434478.000,5412020.000,Turkey River above French Hollow Cr at Elkader (EKDI4-05412020),2359.481,0.116,70.140,42.843,-91.401,588.000,4.000,0.011,0.007,8.000,0.107,-0.286,199.665,889491711.954,814477319.032,9.210
2016,Q_ol,0.895,10.685,0.860,5757.277,2743.629,0.657,-21.776,25.446,2743.629,0.707,-13.175,52.380,0.646,0.740,0.542,-0.132,434514.000,5412500.000,Turkey River at Garber (GRBI4-05412500),4032.614,0.139,80.270,42.740,-91.262,589.000,6.000,0.013,0.006,3.000,-0.110,-0.184,688.208,1556870324.716,1788915153.900,-12.971
2017,Q_ol,0.891,-7.691,0.810,3141.843,1542.172,0.768,-22.010,23.987,1542.172,0.616,12.720,39.271,0.649,0.655,0.619,0.127,434514.000,5412500.000,Turkey River at Garber (GRBI4-05412500),4032.614,0.139,80.270,42.740,-91.262,589.000,6.000,0.010,0.006,2.000,0.121,-0.065,625.022,1573785933.515,1398167405.833,12.561
```
