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
    "baselineTime": 1048, // Route time given speed limits; in seconds.
    "trafficRouteTime": 1920.8845509009625, // Route time given measured traffic; in seconds.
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

The geometry for each segment in the query will be included as a GeoJSON `Feature`, enabling GIS software to draw a map of the roadways. Each `Feature` has properties that include the segment's OSMLR ID and mean speeds at selected days/hours. Here is an example of one of the segment `Feature`s that is included in the above route query:

```javascript
    {
      "type": "Feature",
      "geometry": { // Geometry that can be used to draw this segment on a map using GIS software.
        "type": "LineString",
        "coordinates": [
          [
            121.025955,
            14.618477
          ],
          [
            121.026504,
            14.617617
          ]
        ]
      },
      "properties": {
        "id": {
          "ends_segment": false,
          "begin_percent": 0,
          "end_percent": 1,
          "segment_id": 156833717097,
          "starts_segment": false
        },
        "osmlr_id": 156833717097, // The ID for this OSMLR segment. Can be used to match with other data.
        "speed": 25.933333333333334, // Mean speed on this segment across all selected days/hours; in KPH.
        "speedByHour": [ // Mean speed on this segment at each selected days/hours.
          {
            "dayOfWeek": 1, // 
            "hourOfDay": 7,
            "speedThisHour": 24
          },
          {
            "dayOfWeek": 1,
            "hourOfDay": 8,
            "speedThisHour": 19
          },
          {
            "dayOfWeek": 1,
            "hourOfDay": 9,
            "speedThisHour": 23
          },
          {
            "dayOfWeek": 2,
            "hourOfDay": 7,
            "speedThisHour": 26
          },
          {
            "dayOfWeek": 2,
            "hourOfDay": 8,
            "speedThisHour": 26
          },
          {
            "dayOfWeek": 2,
            "hourOfDay": 9,
            "speedThisHour": 24
          },
          {
            "dayOfWeek": 3,
            "hourOfDay": 7,
            "speedThisHour": 31
          },
          {
            "dayOfWeek": 3,
            "hourOfDay": 8,
            "speedThisHour": 28
          },
          {
            "dayOfWeek": 3,
            "hourOfDay": 9,
            "speedThisHour": 25
          },
          {
            "dayOfWeek": 4,
            "hourOfDay": 7,
            "speedThisHour": 31
          },
          {
            "dayOfWeek": 4,
            "hourOfDay": 8,
            "speedThisHour": 30
          },
          {
            "dayOfWeek": 4,
            "hourOfDay": 9,
            "speedThisHour": 24
          },
          {
            "dayOfWeek": 5,
            "hourOfDay": 7,
            "speedThisHour": 30
          },
          {
            "dayOfWeek": 5,
            "hourOfDay": 8,
            "speedThisHour": 26
          },
          {
            "dayOfWeek": 5,
            "hourOfDay": 9,
            "speedThisHour": 22
          }
        ]
      }
    },
```





## CSV Contents