Analyst UI can run simple queries from a web browser. To do more complex work with Open Traffic data, you may want to export your query results to a data file for further work using desktop software, including Microsoft Excel, Esri ArcGIS, QGIS, RStudio, and equivalents.

## File Formats

Analyst UI can export to two files formats:

- ***GeoJSON***: a map data format, which can be read into GIS software
- ***CSV***: a tabular data format, which can be read into spreadsheet software

## GeoJSON Contents

Both route and region queries can be exported to a GeoJSON file, for sharing and use in GIS software.

The GeoJSON file includes a `FeatureCollection`, with attached `properties` to describe the route or region query. Here is an example of a GeoJSON export for a route query, with annotations:

```javascript
{
  "type": "FeatureCollection",
  "features": [
    ... // Each segment is listed here. They are removed from this example to save space.
  ], 
  "properties": {
    "baselineTime": 1048,
    "trafficRouteTime": 1920.8845509009625,
    "analysisMode": "ROUTE", // The type of analysis being exported: route or region.
    "analysisName": "Route A Weekday Morning Rush", // If a name is set in the UI, it's listed here. Useful to save notes.
    "date": {
      "year": 2017, // Year of data included in this query.
      "week": "32", // Week of that year included in this query; starts with "01" as the first week of the year.
      "dayFilter": [ // Range (inclusive) of days-of-week included in this query.
        0, // First day-of-the-week included in the query; 0 is Monday.
        5  // Last day-of-the-week included in the query; 5 is Friday.
      ],
      "hourFilter": [ // Range (inclusive) of hours-of-day included in this query.
        6,  // Starts with the 6 a.m. hour
        9   // Ends with the 9 a.m. hour
      ]
    }
  }
}
```




The geometry for each segment in the query will be included as a GeoJSON `Feature`, enabling GIS software to draw a map of the roadways. Also attached to each segment `Feature` are a set of properties. Properties include the OSMLR ID for the segment, mean speed across all selected days/hours, mean speeds during each of the selected days/hours.

Properties are also attached to the overall `FeatureCollection` to describe the query. 

When exporting a route query, properties will also be attached to the overall `FeatureCollection`. Overall properties include 

Here is an example GeoJSON export of a "route" query, with annotations:

```json
{
  "type": "FeatureCollection",
  "features": 
  "properties": {
    "analysisMode": "route",
    "analyisName": "",
    "date": {
      "startDate": 1502089200000,
      "endDate": 1502693999999,
      "dateRange": {
        "rangeStart": "2017-07-31T07:00:00.000Z",
        "rangeEnd": "2017-10-02T07:00:00.000Z"
      },
      "dayFilter": null,
      "hourFilter": null,
      "year": 2017,
      "week": "32"
    },
    "baselineTime": 1048,
    "trafficRouteTime": 1659.797780464478
  }
}
```




## CSV Contents