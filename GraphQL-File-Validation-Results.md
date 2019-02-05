This process to get an overview structure data in the CSV file.
* __Mutation File Validation Result__
```
# Mutation
mutation fileValidationResults($input: FileValidationResultsMutationInput!) {
  fileValidationResults(input: $input) {
    id
    foundList
    missingList
    summary
  }
}

# Query variable
{"input": {
  "id": 11
}}

# Result
{
  "data": {
    "fileValidationResults": {
      "id": 11,
      "foundList": "\"{\\\"0\\\":[\\\"Country or Area\\\",[\\\"67% of data a country value.\\\",\\\"33% of data a text value.\\\"],0],\\\"1\\\":[\\\"Element Code\\\",[\\\"100% of data a numeric value.\\\"],0],\\\"2\\\":[\\\"Element\\\",[\\\"100% of data a text value.\\\"],0],\\\"3\\\":[\\\"Year\\\",[\\\"100% of data a date value.\\\"],0],\\\"4\\\":[\\\"Unit\\\",[\\\"100% of data a text value.\\\"],0],\\\"5\\\":[\\\"Value\\\",[\\\"100% of data a numeric value.\\\"],0]}\"",
      "missingList": "\"{\\\"0\\\":\\\"indicator\\\",\\\"1\\\":\\\"filters\\\",\\\"2\\\":\\\"geolocation\\\",\\\"3\\\":\\\"date\\\",\\\"4\\\":\\\"value_format\\\",\\\"5\\\":\\\"value\\\",\\\"6\\\":\\\"comment\\\"}\"",
      "summary": "\"{\\\"0\\\":[[\\\"count\\\",\\\"unique\\\",\\\"top\\\",\\\"freq\\\"],[\\\"3\\\",\\\"2\\\",\\\"Algeria\\\",\\\"2\\\"]],\\\"1\\\":[[\\\"count\\\",\\\"mean\\\",\\\"std\\\",\\\"min\\\",\\\"25%\\\",\\\"50%\\\",\\\"75%\\\",\\\"max\\\"],[\\\"3.0\\\",\\\"41.0\\\",\\\"0.0\\\",\\\"41.0\\\",\\\"41.0\\\",\\\"41.0\\\",\\\"41.0\\\",\\\"41.0\\\"]],\\\"2\\\":[[\\\"count\\\",\\\"unique\\\",\\\"top\\\",\\\"freq\\\"],[\\\"3\\\",\\\"1\\\",\\\"Area Harvested\\\",\\\"3\\\"]],\\\"3\\\":[[\\\"count\\\",\\\"mean\\\",\\\"std\\\",\\\"min\\\",\\\"25%\\\",\\\"50%\\\",\\\"75%\\\",\\\"max\\\"],[\\\"3.0\\\",\\\"2005.6666666666667\\\",\\\"1.5275252316519465\\\",\\\"2004.0\\\",\\\"2005.0\\\",\\\"2006.0\\\",\\\"2006.5\\\",\\\"2007.0\\\"]],\\\"4\\\":[[\\\"count\\\",\\\"unique\\\",\\\"top\\\",\\\"freq\\\"],[\\\"3\\\",\\\"1\\\",\\\"Ha\\\",\\\"3\\\"]],\\\"5\\\":[[\\\"count\\\",\\\"mean\\\",\\\"std\\\",\\\"min\\\",\\\"25%\\\",\\\"50%\\\",\\\"75%\\\",\\\"max\\\"],[\\\"3.0\\\",\\\"8.333333333333334\\\",\\\"6.658328118479393\\\",\\\"1.0\\\",\\\"5.5\\\",\\\"10.0\\\",\\\"12.0\\\",\\\"14.0\\\"]]}\""
    }
  }
}
```

