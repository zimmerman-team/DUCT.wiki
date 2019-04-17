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
    otherRespondent
    howManyRespondents
    editSheet
    dataCleaningTechniques
    otherCleaningTechnique
  }
}
 
# Mutation Variable:
{"input": {
  "haveYouTestedTool": "Don't know",
  "whoDidYouTestWith": ["Enumerators"],
  "consideredSenstive": "Don't know",
  "staffTrained":  "Don't know",
  "askSensitive": "Don't know",
  "selectRespondents": ["Other"],
  "otherRespondent": "Nothing",
  "howManyRespondents": "200",
  "editSheet": "Don't know",
  "dataCleaningTechniques": ["Other"],
  "otherCleaningTechnique": "Nothing"
}}

# ---- DESCRIPTION SURVEYDATA ----- 
# Default values of the SurveyData
# Choices Values
HAVE_TESTED_CHOICES = (
    ('Yes', 'Yes'),
    ('No', 'No'),
    ('Don\'t know', 'Don\'t know'),
)

WHO_TESTED_CHOICES = (
    ('Enumerators', 'Enumerators'),
    ('Colleagues', 'Colleagues'),
    ('Respondents', 'Respondents'),
    (
        'Representative group of respondents',
        'Representative group of respondents'
    ),
)

CONSINDERED_SENSITIVE_CHOICES = (
    ('Yes', 'Yes'),
    ('No', 'No'),
    ('Don\'t know', 'Don\'t know'),
)

HOW_SELECT_RESPONDENTS_CHOICES = (
    ('Simple random sampling', 'Simple random samplimng'),
    ('Stratified sampling', 'Stratified sampling'),
    ('Cluster sampling', 'Cluster sampling'),
    ('Systematic sampling', 'Systematic sampling'),
    ('Multistage sampling', 'Multistage sampling'),
    ('Other', 'Other'),
)

CLEANING_TECHNIQUES_CHOICES = (
    ('Check for outliers', 'Check for outliers'),
    (
        'Delete rows/columns with missing data',
        'Delete rows/columns with missing data'
    ),
    ('Check of geodata', 'Check of geodata'),
    (
        'Check consistency datatype per column',
        'Check consistency datatype per column'
    ),
    (
        'Join, delimite or concatenate data',
        'Join, delimite or concatenate data'
    ),
    ('Other', 'Other'),
)

# SurveyData model with choices values
class SurveyData(models.Model):
    have_you_tested_tool = models.CharField(
        max_length=100,
        help_text='Have you tested the tool in a pilot or with '
                  'a test group before conducting it?',
        choices=HAVE_TESTED_CHOICES)
    who_did_you_test_with = MultiSelectField(
        choices=WHO_TESTED_CHOICES,
        help_text='With who did you test the tool?')
    considered_senstive = models.CharField(
        max_length=100,
        help_text='The data contains information which can be considered '
                  'senstive? (f.e. financial, health,'
                  ' food security information)',
        choices=CONSINDERED_SENSITIVE_CHOICES)
    staff_trained = models.CharField(
        max_length=100,
        help_text='Staff was trained on how to ask the sensitive '
                  'information to avoid influencing the respondent’s answer?',
        choices=CONSINDERED_SENSITIVE_CHOICES)
    ask_sensitive = models.CharField(
        max_length=100,
        help_text='It was possible for respondents to not answer certain '
                  'questions if they found them to personal/sensitive?',
        choices=CONSINDERED_SENSITIVE_CHOICES)
    select_respondents = MultiSelectField(
        choices=HOW_SELECT_RESPONDENTS_CHOICES,
        help_text='How did you select respondents?')
    other_respondent = models.CharField(
        max_length=200, help_text='If other respondent, explain',
        null=True, blank=True, default='')
    how_many_respondents = models.CharField(
        max_length=100,
        help_text='How many respondents were interviewed/participated?')
    edit_sheet = models.CharField(
        max_length=100,
        help_text='Did you clean/edit the data before uploading it?',
        choices=CONSINDERED_SENSITIVE_CHOICES)
    data_cleaning_techniques = MultiSelectField(
        choices=CLEANING_TECHNIQUES_CHOICES,
        help_text='Which data cleaning techniques did you use?')
    other_cleaning_technique = models.CharField(
        max_length=200, help_text='If other respondent, explain',
        null=True, blank=True, default='')
```

* __Mutation to added the SurveyData to the record File .__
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
    surveyData
  }
}
 
# Mutation Variable:
{"input": {
  "id": 1,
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
  "surveyData": "1"
}}
```
* __Mutation for Deleting Dataset and all associated fields.__
```
# Query:
mutation fileDelete($input: FileDeleteMutationInput!) {
  fileDelete(input: $input) {
    id
    message 
  }
}
 
# Query Variable:
{"input": {"id": "4"}}
```