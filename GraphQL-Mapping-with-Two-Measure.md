## Example GraphQL mutations.

To test this feature user this file:
- https://github.com/zimmerman-zimmerman/DUCT/blob/develop/ZOOM/samples/two_mesure_values_num.csv

* __Mutation Mapping.__
```
# Mutation:
mutation mapping($input: MappingMutationInput!) {
  mapping(input: $input) {
    entryId
    data
  }
}
 
# Mutation Variables:
{"input": {
  "data": "{\"metadata_id\":\"2\",\"mapping_dict\":{\"indicator\":[],\"filters\":[\"Count\",\"Rate\",\"Source Type\"],\"geolocation\":[\"Country or Area\"],\"date\":[\"Year\"],\"value_format\":[],\"value\":[\"Count\",\"Rate\"],\"comment\":[]},\"filter_headings\":{\"Count\":\"Count\",\"Rate?\":\"Rate\",\"Source Type\":\"Owner\",\"filters\":\"Type\"},\"extra_information\":{\"empty_entries\":{\"empty_indicator\":\"Indicator value\",\"empty_geolocation\":{\"value\":\"\",\"type\":\"\"},\"empty_filter\":\"\",\"empty_value_format\":{\"Count\":\"Number\",\"Rate\":\"Percentage\"},\"empty_date\":\"\"},\"multi_mapped\":{\"column_heading\":{\"Count\":\"filters\",\"Rate\":\"filters\"},\"column_values\":{\"Count\":\"value\",\"Rate\":\"value\"}},\"point_based_info\":{\"coord\":{\"lat\":\"\",\"lon\":\"\"},\"subnational\":\"\",\"country\":\"\",\"type\":\"\"}}}"
}}

# Result:
{
  "data": {
    "mapping": {
      "entryId": "1",
      "data": "{\"metadata_id\": \"2\", \"mapping_dict\": {\"indicator\": [\"indicator\"], \"filters\": [\"Source Type\", \"filters\"], \"geolocation\": [\"Country or Area\"], \"date\": [\"Year\"], \"value_format\": [\"value_format\"], \"value\": [\"value\"], \"comment\": []}, \"filter_headings\": {\"Count\": \"Count\", \"Rate?\": \"Rate\", \"Source Type\": \"Owner\", \"filters\": \"Type\"}, \"extra_information\": {\"empty_entries\": {\"empty_indicator\": \"Indicator value\", \"empty_geolocation\": {\"value\": \"\", \"type\": \"\"}, \"empty_filter\": \"\", \"empty_date\": \"\"}, \"multi_mapped\": {\"column_heading\": {\"Count\": \"filters\", \"Rate\": \"filters\"}, \"column_values\": {\"Count\": \"value\", \"Rate\": \"value\"}}, \"point_based_info\": {\"coord\": {\"lat\": \"\", \"lon\": \"\"}, \"subnational\": \"\", \"country\": \"\", \"type\": \"\"}}}"
    }
  }
}
```
