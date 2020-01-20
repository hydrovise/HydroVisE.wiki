# Supported data types

HyGIS support visualization of different data types. ist:
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;border-color:black;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;border-color:black;}
.tg .tg-lboi{border-color:inherit;text-align:left;vertical-align:middle}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-0pky"></th>
    <th class="tg-0pky">Supported <br>Data Type</th>
    <th class="tg-0pky">Data <br>Format</th>
    <th class="tg-0pky">Description</th>
  </tr>
  <tr>
    <td class="tg-0pky">Time-series data</td>
    <td class="tg-0pky">Single <br>or Multiple Variables</td>
    <td class="tg-0pky">CSV</td>
    <td class="tg-0pky">Comma Separated Value</td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="4"><br><br><br><br><br><br>Spatial data</td>
    <td class="tg-lboi" rowspan="3">Vector</td>
    <td class="tg-0pky">GeoJSON<br></td>
    <td class="tg-0pky">Geographical data <br>based on JavaScript <br>Object Notation</td>
  </tr>
  <tr>
    <td class="tg-0pky">KML</td>
    <td class="tg-0pky">Keyhole Markup <br>Language</td>
  </tr>
  <tr>
    <td class="tg-0pky">KMZ</td>
    <td class="tg-0pky">Zipped KML</td>
  </tr>
  <tr>
    <td class="tg-lboi">Raster</td>
    <td class="tg-0pky">GeoTIFF</td>
    <td class="tg-0pky">Georeference or <br>geocoded raster <br>imagery using Aldus-Adobe's <br>public domain Tagged-Image File Format</td>
  </tr>
</table>
</table>


HyGIS supports CSV files that are the most common data format for time-series data. Currently, HyGIS supports **GeoJSON**, **KML**, and **KMZ** file formats for **Vector** spatial data. For **Raster** data types it only supports **GeoTIFF** data format.
_Refer to description of each data type in this page to get more information on each data type._
## Comma Separated Value (CSV)
Example CSV file for time-series data.
<pre><code>datetime,flow
2002-01-01 00:00,10
2002-01-01 01:00,11
2002-01-01 02:00,11.5
2002-01-01 03:00,12
2002-01-01 04:00,12.2
.
.
.</code></pre>

Note that the CSV file should have header names (e.g. `datetime`, `flow`) for each column. A CSV file could have multiple columns given that the header names are unique.
The datetime format for the CSV files is **YYYY-MM-DD HH:mm**

## GeoJSON
[GeoJSON](https://geojson.org/) is a JavaScript Object Notation ([JSON](https://www.json.org/json-en.html)) that contains geographical information. This file type is developed for JavaScript to allow convenient geospatial data processing within JavaScript. GeoJSON supports the following geometry types: **Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon**. Geometric objects with additional properties are Feature objects. Sets of features are contained by **FeatureCollection** objects. GeoJSON files can be easily exported from a GIS software (e.g. QGIS, ArcGIS). Here is an example of a GeoJSON file containing a point:

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [44.2,-92]
  },
  "properties": {
    "name": "My observation point"
  }
}
```

## Keyhole Markup  Language (KML)
KML is a file format used to display geographic data in an Earth browser such as Google Earth. KML uses a tag-based structure with nested elements and attributes and is based on the XML standard. All tags are case-sensitive and must appear exactly as they are listed in the [KML Reference](https://developers.google.com/kml/documentation/kmlreference). The Reference indicates which tags are optional. Within a given element, tags must appear in the order shown in the Reference. For a more detailed information on KML files refer to [Google's KML Tutorial](https://developers.google.com/kml/documentation/kml_tut)
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Placemark>
    <name>Simple placemark</name>
    <description>Attached to the ground. Intelligently places itself
       at the height of the underlying terrain.</description>
    <Point>
      <coordinates>-122.0822035425683,37.42228990140251,0</coordinates>
    </Point>
  </Placemark>
</kml>
```

## KMZ
A KMZ file is essentially a Zipped KML that consists of a main KML file and zero or more supporting files that are packaged using a Zip utility into one unit, called an archive. The KMZ file can then be stored and emailed as a single entity.[(reference)](https://developers.google.com/kml/documentation/kmzarchives)


## GeoTIFF

GeoTIFF is a TIFF image that contains _Geographically Referenced_ (i.e. georeferenced) data. The georeference embedded in this data type allows users or a software to infer additional information about map projection, coordinate systems, ellipsoids, datums, and everything else necessary to establish the exact spatial reference for the GeoTIFF file.
