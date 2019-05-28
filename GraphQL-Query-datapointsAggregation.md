__Query group by indicatorName, geolocationCenterLongLat__

```
{
  datapointsAggregation(groupBy: ["indicatorName", "geolocationCenterLongLat"], orderBy: ["indicatorName"], aggregation: ["Sum(value)"], indicatorName_In: ["kenya layer indicators"]) {
    indicatorName
    value
    geolocationCenterLongLat
  }
}
```