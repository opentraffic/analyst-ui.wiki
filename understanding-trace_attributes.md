Response from `trace_attributes` endpoint is a JSON object. It contains a property `edges` which is an array of all edges in the route.

Each edge _may_ have a property `traffic_segments`. It is possible for an edge
not to have a `traffic_segments` property:
  - If the edge is not routable by auto (e.g. pedestrian only)
  - If the edge is a local road (level 2), or otherwise "unimportant", which
    are currently not reported to save space
  - If the road is very new in OSM, so they do not yet have a segments attached.

Right now skipping edges that do not have `traffic_segments` is acceptable.

`traffic_segments`, when it exists, is an array of objects that look like this:

```json
{
  "begin_percent": 0,
  "end_percent": 1,
  "starts_segment": true,
  "ends_segment": false,
  "segment_id": 186730433400
}
```

Here is what these properties appear to mean.

`begin_percent` and `end_percent` are numerical values between 0 and 1 that marks where this segment aligns with the edge, as a percent of the edge length. If `begin_percent` and `end_percent` are 0 and 1 respectively, that means the segment fully overlaps the edge. Note that this does not mean the segment is coterminous (having the same length or extents) with the edge. Similarly, a `begin_percent` value of 0 does not mean the segment actually begins at the start of the edge, nor does an `end_percent` value of 1 mean that the segment also ends at the end of the edge. It is possible for a segment to extend beyond the vertices of the edge, and still have a `begin_percent` value of 0 or an `end_percent` value of 1.

`starts_segment` and `ends_segment` tells us whether the given `segment_id` is part of a sequence of segments with the same `segment_id`. Because a segment can be longer than an edge, it's possible for a series of edges to point to a segment with the same `segment_id`. If `starts_segment` is `true`, that means the next edge should continue with the same segment. If `ends_segment` is `true`, that means the next segment (if any) is a different `segment_id`, and the preceding edge should have the same `segment_id`. If `starts_segment` and `ends_segment` is both `false`, that means the segment lies within a sequence of identical `segment_id`s. If `starts_segment` and `ends_segment` is both `true`, that does _not_ mean the segment is coterminous with the edge. This is because a segment might continue beyond the boundaries of the edge, but this is only concerned with the start and end points of the route. The `starts_segment` of the first segment of the first edge of a route is always `true` even if the segment actually starts earlier in space, but the requested route starts later than that point.

`segment_id` is an encoding of three values: the level, segment, and tile index.

