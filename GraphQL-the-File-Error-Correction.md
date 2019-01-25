* __Query of the FileErrorCorrection to get the command field of the existing File__
```
# Query:
{
  allFileErrorCorrection(entryId: 9) {
    edges {
      node {
        entryId
        command
      }
    }
  }
}

# Result
{
  "data": {
    "allFileErrorCorrection": {
      "edges": [
        {
          "node": {
            "entryId": "9",
            "command": "\"{\\\"file_id\\\":9,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\""
          }
        }
      ]
    }
  }
}