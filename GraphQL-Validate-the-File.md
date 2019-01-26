* __Mutaion to validate a File__
```
# Mutation
mutation fileValidate($input: FileValidateMutationInput!) {
  fileValidate(input: $input) {
    id
    success
    error
  }
}

# Query variable
{"input": {
  "id": 12
}}

# Result
{
  "data": {
    "fileValidate": {
      "id": 12,
      "success": true,
      "error": null
    }
  }
}
``` 