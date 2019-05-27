* __Mutation Mapping.__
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

* __Query Mapping.__
```
# Query
{
  allMappings(entryId: 59) {
    edges {
      node {
        entryId
        data
        status
        errorMessage
        taskId
      }
    }
  }
}

# Result:
{
  "data": {
    "allMappings": {
      "edges": [
        {
          "node": {
            "entryId": "59",
            "data": "{\"metadata_id\": \"211\", \"mapping_dict\": {\"date\": [\"Period\"], \"value\": [\"Number\"], \"comment\": [\"Source\"], \"filters\": [\"Subgroup\"], \"indicator\": [\"Indicator\"], \"geolocation\": [\"Post Code\"], \"value_format\": [\"Unit\"]}, \"filter_headings\": {\"Subgroup\": \"Subgroup\"}, \"extra_information\": {\"multi_mapped\": {\"column_values\": {}, \"column_heading\": {}}, \"empty_entries\": {\"empty_date\": \"\", \"empty_value\": \"\", \"empty_filter\": \"\", \"empty_indicator\": \"\", \"empty_geolocation\": {\"type\": \"\", \"value\": \"\"}, \"empty_value_format\": {}}, \"point_based_info\": {\"type\": \"\", \"coord\": {\"lat\": \"\", \"lon\": \"\"}, \"country\": \"\", \"subnational\": \"\"}}}",
            "status": "SUCCESS",
            "errorMessage": "",
            "taskId": "b5d65a01-580d-480e-9a73-550deedd276f"
          }
        }
      ]
    }
  }
}
```
