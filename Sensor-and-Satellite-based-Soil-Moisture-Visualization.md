Satellite remote sensing techniques have emerged in recent years for observation of different geophysical variables in global scale. However, similar to any measurement technique, the data provided by remote sensing techniques are also subject to uncertainty. For example, satellite-based soil moisture estimations are prone to more uncertainty in regions with dense vegetation. Therefore, evaluation is an important step for systematic application of these data products. In this example, we construct a HydroVisE instance that allows evaluate satellite-based soil moisture with reference data in an interactive environment.   

Example demo and **config** file for implemented HydroVisE web-app for visualization of field sensor and multiple satellite-based soil moisture products

![Spatio-temporal visualization of field sensor and satellite-based soil moisture products](images/UseCaseDemos/SSMA_HydroVisE.gif)

Here is the config file used for creating this instance of HydroVisE:
```json
{
  "page":{
    "title": "HydroVisE - Sensor and Satellite based Soil Moisture Visualization"
  },
  "data_part": {
    "min_val": 2015,
    "max_val": 2018,
    "step": 1,
    "initial": 2015
  },
  "traces": {
    "t1": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://s-iihr50.iihr.uiowa.edu/hydro-analytics.net/services/get_smap.php?path=smap_l3/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": ".csv",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "SMAP L3",
        "line": {
          "width": 2,
          "color": "red"
        }
      }
    },
    "t2": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://s-iihr50.iihr.uiowa.edu/hydro-analytics.net/services/get_smap.php?path=smos/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": ".csv",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "SMOS Soil Moisture",
        "line": {
          "width": 2,
          "color": "blue"
        }
      }
    },
    "t3": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://s-iihr50.iihr.uiowa.edu/hydro-analytics.net/services/get_smap.php?path=smap_l4_surface/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": ".csv",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "SMAP L4 Surface",
        "line": {
          "width": 2,
          "color": "#9DFF46"
        }
      }
    },
    "t4": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://s-iihr50.iihr.uiowa.edu/hydro-analytics.net/services/get_smap.php?path=smap_l4_rootzone/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": ".csv",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "SMAP L4 Rootzone",
        "line": {
          "width": 2,
          "color": "#59BA02"
        }
      }
    },
    "t5": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://s-iihr50.iihr.uiowa.edu/hydro-analytics.net/services/get_smap.php?path=smap_l4_profile/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": ".csv",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "SMAP L4 Profile",
        "line": {
          "width": 2,
          "color": "#2F6300"
        }
      }
    },
    "t6": {
      "template": {
        "var": [
          "yr",
          "comID"
        ],
        "path_format": "http://hydroiowa.org/dserv/get_sm_top.php?path=/{0}/{1}"
      },
      "dynamic": 0,
      "group": 0,
      "prod": "sm",
      "extension": "",
      "modeEnabled": false,
      "x_name": "dt",
      "y_name": "sm",
      "style": {
        "type": "scattergl",
        "mode": "markers",
        "name": "Gage Soil Moisture",
        "line": {
          "width": 2,
          "color": "black"
        }
      }
    }
  },
  "plotlyLayout": {
    "margin": {
      "l": 100,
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
      "title": "Soil Moisture (cm<sup>3</sup>/cm<sup>3</sup>)",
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
    "initMD": "-04-01 00:00:00",
    "finalMD": "-10-01 00:00:00"
  },
  "controls": {
    "baseMapType": {
      "v1": {
        "var_id": "light_all",
        "var_name": "Light",
        "onEvent": "basemap_changer",
        "selected": true
      },
      "v2": {
        "var_id": "Dark",
        "var_name": "Dark",
        "onEvent": "basemap_changer",
        "selected": false
      },
      "v3": {
        "var_id": "Esri Imagery",
        "var_name": "Esri Imagery",
        "onEvent": "basemap_changer",
        "selected": false
      },
      "v4": {
        "var_id": "Toner",
        "var_name": "Toner",
        "onEvent": "basemap_changer",
        "selected": false
      }
    }
  },
  "mapLayers": {
    "smGages.geojson": {
      "fnPath": "data/staticLayers/kmls/smGages.geojson",
      "fn": "smGages.geojson",
      "var_name": "Soil Moisture Gage",
      "onEvent": "toggLyrStd",
      "selected": false
    },
    "IACounties.geojson": {
      "fnPath": "data/staticLayers/kmls/IACounties.geojson",
      "fn": "IACounties.geojson",
      "var_name": "IA Counties",
      "onEvent": "toggLyrStd",
      "selected": false
    }
  },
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
  },
  "mapMarkers": {
    "fnPath": "configs/project4/smap_grid.geojson",
    "geomType": "grid",
    "alias": "SMAP Grid",
    "extension": "geojson",
    "comIDName": "grid_xy",
    "disabled_markerAttrs": {
      "template": {
        "var": [],
        "path_format": "http://s-iihr51.iihr.uiowa.edu/hydro-analytics.net/metricsV1.csv"
      },
      "comID": "grid_xy"
    },
    "onEachFeature":{
      "click": "clickFeature",
      "mouseover": "highlightFeature",
      "mouseout": "resetHighlight"
    },
    "plotTitle": {
      "template": {
        "var": ["grid_xy"],
        "format": "grid_xy: {0}"
      }
    },
    "tooltip": {
      "template": {
        "var": [
          "grid_xy"
        ],
        "format": "comID: {0}"
      },
      "format": "",
      "propertires": [
        "grid_xy"
      ]
    },
    "style": {
      "radius": 8,
      "color": "gray",
      "weight": 1,
      "opacity": 0.5,
	  "fillOpacity": 0
    }
  },
  "spatialData": {
    "SMAP": {
      "fnPath": "SpatialData/SMAPL3v2",
      "extension": ".tif",
      "name": "SMAP",
      "timestamps": {
        "fnPath": "SpatialData/timestamps/SMAPL3v2.json",
        "extension": "json"
      },
		"style":{
			"nBins": 5,
			"method": "equidistant",
			"range" :[0, 0.5],
			"colorPalette":["#fafa6e", "#003d89"],
			"title": "SMAP Soil Moisture (cm3/cm3)"
		}
    }
  },
  "timeSelectorLayout": {
    "margin": {
      "l": 100,
      "r": 80,
      "b": 30,
      "t": 10,
      "pad": 0
    },
    "yaxis": {
      "fixedrange": true,
      "visible": false,
      "autorange": true
    },
    "xaxis": {
      "type": "date"
    },
    "autosize": true,
    "paper_bgcolor": "#ccc"
  },
  "customBaseMap": {
    "url": "data/staticLayers/kmls/ifc_net3_simp.geojson",
    "name" : "River Network",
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
    "propoertyName": "h_order"
  }
}
```
