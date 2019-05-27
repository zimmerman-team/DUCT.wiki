* __Mutation for Mapping.__
```
# Query:
mutation mapping($input: MappingMutationInput!) {
  mapping(input: $input) {
    entryId
    data
    status
    errorMessage
    taskId
  }
}

# Variables:
{"input": {
  "data": "{\"metadata_id\":\"211\",\"mapping_dict\":{\"indicator\":[\"Indicator\"],\"filters\":[\"Subgroup\"],\"geolocation\":[\"Post Code\"],\"date\":[\"Period\"],\"value_format\":[\"Unit\"],\"value\":[\"Number\"],\"comment\":[\"Source\"]},\"filter_headings\":{\"Subgroup\":\"Subgroup\"},\"extra_information\":{\"empty_entries\":{\"empty_indicator\":\"\",\"empty_geolocation\":{\"value\":\"\",\"type\":\"\"},\"empty_filter\":\"\",\"empty_value_format\":{},\"empty_date\":\"\",\"empty_value\":\"\"},\"multi_mapped\":{\"column_heading\":{},\"column_values\":{}},\"point_based_info\":{\"coord\":{\"lat\":\"\",\"lon\":\"\"},\"subnational\":\"\",\"country\":\"\",\"type\":\"\"}}}"
}}

# Result:
{
  "data": {
    "mapping": {
      "entryId": "59",
      "data": "{\"metadata_id\": \"211\", \"mapping_dict\": {\"indicator\": [\"Indicator\"], \"filters\": [\"Subgroup\"], \"geolocation\": [\"Post Code\"], \"date\": [\"Period\"], \"value_format\": [\"Unit\"], \"value\": [\"Number\"], \"comment\": [\"Source\"]}, \"filter_headings\": {\"Subgroup\": \"Subgroup\"}, \"extra_information\": {\"empty_entries\": {\"empty_indicator\": \"\", \"empty_geolocation\": {\"value\": \"\", \"type\": \"\"}, \"empty_filter\": \"\", \"empty_value_format\": {}, \"empty_date\": \"\", \"empty_value\": \"\"}, \"multi_mapped\": {\"column_heading\": {}, \"column_values\": {}}, \"point_based_info\": {\"coord\": {\"lat\": \"\", \"lon\": \"\"}, \"subnational\": \"\", \"country\": \"\", \"type\": \"\"}}}",
      "status": "INITIAL",
      "errorMessage": "",
      "taskId": ""
    }
  }
}
```