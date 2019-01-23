## Example GraphQL mutations.
-------
* __Mutation for Indicator.__
```
# Query:
mutation indicator($input: IndicatorMutationInput!) {
  indicator(input: $input) {
    name
    description
    fileSource
  }
}
 
# Query Variable:
{"input": {
  "name": "test.name.1",
  "description": "test.description.1",
  "fileSource": "2"
}}
```
Note: FileSource should be value of the field of entryId of the model 
FileSource and the data for this table also automatically comes from the 
Mapping and maybe does not need to have a mutation module on this table.  


* __Mutation for Mapping.__
```
# Mutation:
mutation mapping($input: MappingMutationInput!) {
  mapping(input: $input) {
    id
    file
    data
  }
}
 
# Mutation Variables:
{"input": {
  "file": "9",
  "data": "{\"id\": \"9\", \"dict\": {\"indicator\": [\"Indicator\"], \"value_format\": [\"Unit\"],  \"geolocation\": [\"Area\"], \"value\": [\"Data Value\"], \"date\": [\"Time Period\"], \"comment\": [\"Source\"], \"filters\": [\"Subgroup\"], \"headings\": {\"Subgroup\": \"Subgroup\"}}}"
}}
```
Note: the fileSource value  should be id of the FileSource.

* __Mutation for FileSource.__
```
# Mutation:
mutation fileSource($input: FileSourceMutationInput!) {
  fileSource(input: $input) {
    name
  }
}
 
# Mutation Variable:
{"input": {
  "name": "The one"
}}
```
* __Mutation to create the record File.__
```
# Mutation:
mutation file($input: FileMutationInput!) {
  file(input: $input) {
    id
    title
    description
    containsSubnationalData
    organisation
    maintainer
    dateOfDataset
    methodology
    defineMethodology
    updateFrequency
    comments
    accessibility
    dataQuality
    numberOfRows
    fileTypes
    location
    source
    file
  }
}
 
# Mutation Variable:
{"input": {
  "title": "test",
  "description": "test",
  "containsSubnationalData": true,
  "organisation": "test",
  "maintainer": "test",
  "dateOfDataset": "2009-01-01",
  "methodology": "test",
  "defineMethodology": "tets",
  "updateFrequency": "test",
  "comments": "test",
  "accessibility": "p",
  "dataQuality": "test",
  "numberOfRows": 1,
  "fileTypes": "csv",
  "location": "1",
  "source": "1",
  "file": "datasets/AIDSinfotest.csv"
}}
```
* __Mutation for FileTags.__
```
# Mutation:
mutation fileTags($input: FileTagsMutationInput!) {
  fileTags(input: $input) {
    id
    name
  }
}
 
# Mutation Variable:
{"input": {
  "name": "Aidsfonds"
}}
```

* __Mutation to update the record File & added tags to it.__
```
# Mutation:
mutation file($input: FileMutationInput!) {
  file(input: $input) {
    id
    title
    description
    containsSubnationalData
    organisation
    maintainer
    dateOfDataset
    methodology
    defineMethodology
    updateFrequency
    comments
    accessibility
    dataQuality
    numberOfRows
    fileTypes
    location
    source
    file
  }
}
 
# Mutation Variable:
{"input": {
  "title": "test",
  "description": "test",
  "containsSubnationalData": true,
  "organisation": "test",
  "maintainer": "test",
  "dateOfDataset": "2009-01-01",
  "methodology": "test",
  "defineMethodology": "tets",
  "updateFrequency": "test",
  "comments": "test",
  "accessibility": "p",
  "dataQuality": "test",
  "numberOfRows": 1,
  "fileTypes": "csv",
  "location": "1",
  "source": "1",
  "file": "datasets/AIDSinfotest.csv",
  "tags": [{"name": "Aidsfonds"}]
}}
```

* __Mutation for SurveyData.__
```
# Mutation:
mutation surveyData($input: SurveyDataMutationInput!) {
  surveyData(input: $input) {
    id
    haveYouTestedTool
    whoDidYouTestWith
    consideredSenstive
    staffTrained
    askSensitive
    selectRespondents
    other
    howManyRespondents
    editSheet
    dataCleaningTechniques
  }
}
 
# Mutation Variable:
{"input": {
  "haveYouTestedTool": "Don't know",
  "whoDidYouTestWith": ["Enumerators"],
  "consideredSenstive": "Don't know",
  "staffTrained":  "Don't know",
  "askSensitive": "Don't know",
  "selectRespondents": ["Simple random sampling"],
  "other": "Nothing",
  "howManyRespondents": "200",
  "editSheet": "Don't know",
  "dataCleaningTechniques": ["Check for outliers"]
}}
```