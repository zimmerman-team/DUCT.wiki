The process of the File Error Correction should be applied before a mapping process. This process is not working after the File has been mapped.
* __Query to get the command field of the existing File__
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
```
* __Mutaion to get the result using the command value (copy the value comand to the query variable)__
```
# Mutation:
mutation fileErrorCorrection($input: FileErrorCorrectionMutationInput!) {
  fileErrorCorrection(input: $input) {
    id
    command
    result
  }
}

# Query variable:
{"input": {
  "id": 9,
  "command": "\"{\\\"file_id\\\":9,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\""
}}

# Result: (to get the result of the data from CSV file)
{
  "data": {
    "fileErrorCorrection": {
      "id": 9,
      "command": "\"{\\\"file_id\\\":9,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\"",
      "result": "\"{\\\"data_table\\\":\\\"[{\\\\\\\"line no.\\\\\\\": 0, \\\\\\\"index\\\\\\\": \\\\\\\"0\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2007\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"10\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 1, \\\\\\\"index\\\\\\\": \\\\\\\"1\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2006\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"1\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 2, \\\\\\\"index\\\\\\\": \\\\\\\"2\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2005\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"12\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 3, \\\\\\\"index\\\\\\\": \\\\\\\"3\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2004\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"14\\\\\\\"}]\\\",\\\"total_amount\\\":4,\\\"columns\\\":[\\\"Country or Area\\\",\\\"Element Code\\\",\\\"Element\\\",\\\"Year\\\",\\\"Unit\\\",\\\"Value\\\"],\\\"error_data\\\":{}}\""
    }
  }
}
```
* __Mutaion to find & replace a value of the column__
```
# Mutation
mutation fileErrorCorrection($input: FileErrorCorrectionMutationInput!) {
  fileErrorCorrection(input: $input) {
    id
    command
    result
  }
}

# Query variable:
# filter_column_heading = "Element Code" 
# find_value = "31"
# replace_value = "41"
# filter_toggle = true
# replace_pressed = true
{"input": {
  "id": 11,
  "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"31\\\",\\\"filter_column_heading\\\":\\\"Element Code\\\",\\\"filter_toggle\\\":true,\\\"replace_value\\\":\\\"41\\\",\\\"replace_pressed\\\":true,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\""
}}

# Result
{
  "data": {
    "fileErrorCorrection": {
      "id": 11,
      "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"31\\\",\\\"filter_column_heading\\\":\\\"Element Code\\\",\\\"filter_toggle\\\":true,\\\"replace_value\\\":\\\"41\\\",\\\"replace_pressed\\\":true,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\"",
      "result": "\"{\\\"data_table\\\":\\\"[{\\\\\\\"line no.\\\\\\\": 0, \\\\\\\"index\\\\\\\": \\\\\\\"0\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2007\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"10\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 1, \\\\\\\"index\\\\\\\": \\\\\\\"1\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2006\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"1\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 2, \\\\\\\"index\\\\\\\": \\\\\\\"2\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2005\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"12\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 3, \\\\\\\"index\\\\\\\": \\\\\\\"3\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2004\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"14\\\\\\\"}]\\\",\\\"total_amount\\\":4,\\\"columns\\\":[\\\"Country or Area\\\",\\\"Element Code\\\",\\\"Element\\\",\\\"Year\\\",\\\"Unit\\\",\\\"Value\\\"],\\\"error_data\\\":{}}\""
    }
  }
}
```
* __Mutation to delete one or more rows__
```
# Mutation
mutation fileErrorCorrection($input: FileErrorCorrectionMutationInput!) {
  fileErrorCorrection(input: $input) {
    id
    command
    result
  }
}

# Query variables:
# delete = true
# delete_data.row_keys = [2]
{"input": {
  "id": 11,
  "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":true,\\\"delete_data\\\":{\\\"row_keys\\\":[2]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\""
}}

# Result:
{
  "data": {
    "fileErrorCorrection": {
      "id": 11,
      "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":true,\\\"delete_data\\\":{\\\"row_keys\\\":[2]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":\\\"\\\",\\\"cell_value\\\":\\\"\\\"}}\"",
      "result": "\"{\\\"data_table\\\":\\\"[{\\\\\\\"line no.\\\\\\\": 0, \\\\\\\"index\\\\\\\": \\\\\\\"0\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2007\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"10\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 1, \\\\\\\"index\\\\\\\": \\\\\\\"1\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2006\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"1\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 2, \\\\\\\"index\\\\\\\": \\\\\\\"2\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2004\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"14\\\\\\\"}]\\\",\\\"total_amount\\\":3,\\\"columns\\\":[\\\"Country or Area\\\",\\\"Element Code\\\",\\\"Element\\\",\\\"Year\\\",\\\"Unit\\\",\\\"Value\\\"],\\\"error_data\\\":{}}\""
    }
  }
}
```
* __Mutation to update a value of the cell__
<br/>In this process, we change a value of the cell "Country or Area" with wrong country name is "azil". This is needed to check an error data for next step.  
```
# Mutation
mutation fileErrorCorrection($input: FileErrorCorrectionMutationInput!) {
  fileErrorCorrection(input: $input) {
    id
    command
    result
  }
}

# Query variable
# update = true
# update_data.column = "Country or Area"
# update_data.line_no = 2
# update_data.cell_value = 'azil'
{"input": {
  "id": 11,
  "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":true,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"Country or Area\\\",\\\"line_no\\\":2,\\\"cell_value\\\":\\\"azil\\\"}}\""
}}

# Result
{
  "data": {
    "fileErrorCorrection": {
      "id": 11,
      "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":false,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":true,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"Country or Area\\\",\\\"line_no\\\":2,\\\"cell_value\\\":\\\"azil\\\"}}\"",
      "result": "\"{\\\"data_table\\\":\\\"[{\\\\\\\"line no.\\\\\\\": 0, \\\\\\\"index\\\\\\\": \\\\\\\"0\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2007\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"10\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 1, \\\\\\\"index\\\\\\\": \\\\\\\"1\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2006\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"1\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 2, \\\\\\\"index\\\\\\\": \\\\\\\"2\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"azil\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"41\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2004\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"14\\\\\\\"}]\\\",\\\"total_amount\\\":3,\\\"columns\\\":[\\\"Country or Area\\\",\\\"Element Code\\\",\\\"Element\\\",\\\"Year\\\",\\\"Unit\\\",\\\"Value\\\"],\\\"error_data\\\":{}}\""
    }
  }
}
```
* __Mutation to check the error data__
```
# Mutation
mutation fileErrorCorrection($input: FileErrorCorrectionMutationInput!) {
  fileErrorCorrection(input: $input) {
    id
    command
    result
  }
}

# Query variable:
# toggle_error = true.
{"input": {
  "id": 11,
  "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":true,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":0,\\\"cell_value\\\":\\\"\\\"}}\""
}}

# The result can see on the value of error data
{
  "data": {
    "fileErrorCorrection": {
      "id": 11,
      "command": "\"{\\\"file_id\\\":11,\\\"start_pos\\\":0,\\\"end_pos\\\":10,\\\"type\\\":\\\"csv\\\",\\\"find_value\\\":\\\"\\\",\\\"filter_column_heading\\\":\\\"\\\",\\\"filter_toggle\\\":false,\\\"replace_value\\\":\\\"\\\",\\\"replace_pressed\\\":false,\\\"error_toggle\\\":true,\\\"error_data\\\":{},\\\"delete\\\":false,\\\"delete_data\\\":{\\\"row_keys\\\":[]},\\\"update\\\":false,\\\"update_data\\\":{\\\"changeHeader\\\":\\\"\\\",\\\"header_value\\\":\\\"\\\",\\\"header_tobe_changed\\\":\\\"\\\",\\\"column\\\":\\\"\\\",\\\"line_no\\\":0,\\\"cell_value\\\":\\\"\\\"}}\"",
      "result": "\"{\\\"data_table\\\":\\\"[{\\\\\\\"line no.\\\\\\\": 0, \\\\\\\"index\\\\\\\": \\\\\\\"0\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2007\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"10\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 1, \\\\\\\"index\\\\\\\": \\\\\\\"1\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2006\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"1\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 2, \\\\\\\"index\\\\\\\": \\\\\\\"2\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"azil\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2005\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"12\\\\\\\"}, {\\\\\\\"line no.\\\\\\\": 3, \\\\\\\"index\\\\\\\": \\\\\\\"3\\\\\\\", \\\\\\\"Country or Area\\\\\\\": \\\\\\\"Algeria\\\\\\\", \\\\\\\"Element Code\\\\\\\": \\\\\\\"31\\\\\\\", \\\\\\\"Element\\\\\\\": \\\\\\\"Area Harvested\\\\\\\", \\\\\\\"Year\\\\\\\": \\\\\\\"2004\\\\\\\", \\\\\\\"Unit\\\\\\\": \\\\\\\"Ha\\\\\\\", \\\\\\\"Value\\\\\\\": \\\\\\\"14\\\\\\\"}]\\\",\\\"total_amount\\\":4,\\\"columns\\\":[\\\"Country or Area\\\",\\\"Element Code\\\",\\\"Element\\\",\\\"Year\\\",\\\"Unit\\\",\\\"Value\\\"],\\\"error_data\\\":{\\\"error_messages\\\":{\\\"2|Country or Area\\\":\\\"Found a text value instead of the most populous value country.\\\"}}}\""
    }
  }
} 