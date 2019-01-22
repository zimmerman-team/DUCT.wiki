## Overview
This page contains the logic needed for mapping a CSV file to the backend data model. This will entail all information required for the backend and the different rules that will apply depending on what the user selects within their mapping.

A dictionary is sent by the backend which the front-end must fill out. This dictionary is listed below as MAPPING_DICT. 
```
#Location indicators.models
#Main mapping information, will contain a list of columns corresponding to data model
MAPPING_HEADINGS = {
    'indicator': [],
    'filters': [],
    'geolocation': [],
    'date': [],
    'value_format': [],
    'value': [],
    'comment': [],
}
 
#Heading to give each column selected as a filter, dictionary format -> {file column heading: desired heading value}
FILTER_HEADINGS = 'filter_headings'
 
EXTRA_INFORMATION = {
    'empty_entries': #Values that are compulsory, if mapping is not provided then user must enter value for empty mapping                               
        {
            'empty_indicator': '',
            'empty_geolocation': {'value':'', 'type':''}, #Value of chosen geolocation. Type of geolocation chosen Regional, Subnational or Country
            'empty_filter': '',
            'empty_value_format': {}, #File column heading: associated data type (Numeric percentage etc)
            'empty_date': ''
        },
    'multi_mapped':
        {
            'column_heading': {}, #Columns heading within file that are associated with datamodel, dictionary format
            'column_values': {}, #The values within a particular column that are associated with datamodel, dictionary format
        },
    'point_based_info':
        {
            'coord': {'lat': '', 'lon': ''}, #Coordinates of point
            'subnational': '',  #Subnational region point lies in
            'country': '', #Country point lies in
            'type': '', #Type of point based_data. eg. Hospital, School, encounter, attack etc
        }
}
 
#This MAPPING_DICT is what is filled out by the front end
MAPPING_DICT = {
    'metadata_id': '',
    'mapping_dict': MAPPING_HEADINGS,
    FILTER_HEADINGS: {},
    'extra_information': EXTRA_INFORMATION
}
```
## Mapping 1: One to one mapping
Lets take an example file below which we will call test.csv which has 10 headings: Indicator, Unit, Subgroup, Area, Area ID, Time Period, Source, Data Value and Footnotes.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv1.png)

The user will select what each column relates to within a CSV file according to the relevant heading listed in MAPPING_HEADINGS denoted by mapping_dict in MAPPING_DICT. The MAPPING_HEADINGS are the fields within our data model. This CSV the user will map the dictionary as follows:
```
 MAPPING_DICT['mapping_dict'] = {
    'indicator': ['Indicator'],
    'filters': ['Subgroup'],
    'geolocation': ['Area ID'],
    'date': ['Time Period'],
    'value_format': ['Unit'],
    'value': ['Data Value'],
    'comment': ['Footnotes'],
}
```
Note that Geolocation had two choices: Area and Area ID. The mapping will only take one for the data model field Geolocation unless the data is point based (see section on point based data).

Once a user has provided a mapping as above, the user will be asked if they want to change the heading given to their chosen filters. We call this the filter heading. In this scenario the user has chosen the column Subgroup as a filter. By default, the filter Subgroup will be used as the filter heading as indicated by Scenario 1 below. If the user is happy is not happy with this name they can change it. Perhaps the user believes that these filters should be labelled as 'Categories'. In this case the user would change the default Subgroup to Categories as shown in Scenario 2 below.
```
#Scenario 1
MAPPING_DICT[FILTER_HEADINGS]: {'Subgroup': 'Subgroup'} #Column Subgroup has filter heading Subgroup
 
#Scenario 2
MAPPING_DICT[FILTER_HEADINGS]: {'Subgroup': 'Categories'} #Column Subgroup has filter heading Categories
```
As you can see this mapping is a one to one mapping with each column in the file mapping with one part of the data model. This is an ideal scenario as the file is laid out perfectly for our data model. Note also that each part of the data model has a file column associated with it but this is not always the case.

## Mapping 2: Missing values
The following columns within MAPPING_HEADINGS are mandatory: indicator, filters, geolocation, date, value_format, value. We will call these compulsory headings. These are considered essential for the backend data model to remain consistent. However, this information is not always given in a CSV file. For some of these files, we can ask the user to enter a value for the missing part of the data model. The only exception to this is value in compulsory headings. If there are no values being stored in the file, the file doesn't contain informative values for mapping. Lets use an example file test2.csv with the column headings: Subgroup, Time Period, Data Value.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv2.png)

The user completes their mapping as follows:
```
MAPPING_DICT['extra_information']['empty_entries'] = {
            'empty_indicator': 'People living with HIV',
            'empty_geolocation': {'value':'Lesotho', 'type':'country'},
            'empty_filter': '',
            'empty_value_format': {'Data Value': 'Numeric'},
            'empty_date': ''
        }
```
For empty indicators, filters and dates a string is inputted of the user's choice. The choice for date should have a time/date format, currently only years are accepted. For an empty geolocation, a user is given a choice of subnational, country and region. Once picking a type (in our example they chose a country) they choose a value (the country Lesotho in the example). For the empty value_format field, we ask the user to denote what formats are the values within the column associated with the value field. This is provided as a dictionary with key being a column selected as a value and the value in the dictionary being the value format to associate with the column.

One special case is if filters was empty and we would provided the filter 'Filter',  we would still ask what heading they would like to give their filter. in this scenario we use a default key filters when inputting this heading for the empty filter.
```
MAPPING_DICT['mapping_dict']['filters'] = {}
MAPPING_DICT['extra_information']['empty_entries']['empty_filter'] = 'Filter'
 
MAPPING_DICT[FILTER_HEADINGS]: {'filters': 'Category'} #Empty filter will have a filter heading Category
```
## Mapping 3: Point-based data
A special type of geodata that can be mapped by the data mapper is point based data or location data denoted by a latitude and longitude point. An example of a file, test3.csv, with three headings : County, new infections, Lat location 1 and Long location 1. This is an example of a file with point-based data.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv3.png)

The full mapping for a file can be found below.
```
MAPPING_DICT['mapping_dict'] = {
    'indicator': [],
    'filters': [],
    'geolocation': ['Lat location 1', 'Long location 1', 'County'],
    'date': [],
    'value_format': [],
    'value': ['new infections'],
    'comment': [],
}
 
MAPPING_DICT['extra_information']['empty_entries'] = {
            'empty_indicator': 'People living with new infections',
            'empty_geolocation': {},
            'empty_filter': 'Amount affected',
            'empty_value_format': {'new infections': 'Numeric'},
            'empty_date': '2017'
        }
 
MAPPING_DICT[FILTER_HEADINGS]: {'filters': 'Categories'}
```

Geolocation has 3 file columns mapped to it: Lat location 1, Long location 1 and County. If geolocation has more than one file column then the user should be asked if they are trying to map point-based data. If the user is then they need to indicate which column is related to latitude and which is related to longitude. This part is compulsory. If the file has the available data the user can map columns for subnational area and/or country that the latitude and longitude point resides in. The user can also give information on what the point relates to it (denoted by type), this could be a location of a hospital, School, violent encounter etc.
```
MAPPING_DICT['extra_information']['point_based_info'] =
        {
            'coord': {'lat':'Lat location 1', 'lon': 'Long location 1'},
            'subnational': 'County',
            'country': '',
            'type': '', #Could be hospital/School/Attack etc
        }
```

## Mapping 4: One to many categories

So far we have been dealing with scenarios where there is only one filter but many csv files have many filters, Test4 is file with just that have three filters: Sex, Estimate Type and Age.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv4.png)

In the previous examples for filters, all the necessary filter information was wrapped into on column called 'Subgroup'. This might not always be desirable or the file might not simply have just one filter.

The mapping for this file would be as follows:
```
MAPPING_DICT['mapping_dict'] = {
    'indicator': ['Indicator'],
    'filters': ['Sex', 'Age', 'Estimate Type'],
    'geolocation': ['Area ID'],
    'date': ['Time Period'],
    'value_format': ['Unit'],
    'value': ['Data Value'],
    'comment': ['Footnotes'],
}
 
MAPPING_DICT[FILTER_HEADINGS]: {
    'Sex': 'Sex',
    'Age': 'Age',
    'Estimate Type': 'Estimate'
}
```
Three columns are mapped to filters, each of these filters are also given a filter heading. Filters can be mapped to multiple columns and as seen previously geolocation can be also mapped to multiple columns when dealing with point-based data. Date and value can also have multiple mappings but only in a certain situation.(See next section)

## Mapping 5: Many to many
The last file, test5.csv, is the first file to have numeric values for multiple columns.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv5.png)

The columns Count and Rate both have values that we would like to save and the display in a visualisation. As both Count and Rate are two different values and are part of the same row, we need a way to distinguish between them. We need to distinguish between the information of row combined with the Count columns and the information of the row combined with the Rate column. That way in our API we can isolate between the count of People living with HIV and the rate of People living with HIV. To be able to filter it we need to indicate that it is a filter as well as a value. This give the following mapping:

```
MAPPING_DICT['mapping_dict'] = {
    'indicator': ['Indicator'],
    'filters': ['Sex', 'Age', 'Estimate Type', 'Count', 'Rate'],
    'geolocation': ['Area ID'],
    'date': ['Time Period'],
    'value_format': ['Unit'],
    'value': ['Count', 'Rate'],
    'comment': ['Footnotes'],
}
 
MAPPING_DICT[FILTER_HEADINGS]: {
    'Sex': 'Sex',
    'Age': 'Age',
    'Estimate Type': 'Estimate',
    'Count': 'Count',
    'Rate': 'Rate'
}
```
The system needs to be told which part of the data model does the column heading belong to. Also we need to provide value formats for the columns listed as values.

```
MAPPING_DICT['extra_information']['empty_entries']['empty_value_format'] = {
    'Count': 'Numeric',
    'Rate': 'Percentage'   
}
 
MAPPING_DICT['extra_information']['multi_mapped']:
{
    'column_heading': {'Count': 'filters', 'Rate': 'filters'}, #Column headings are listed as a filter
    'column_values': {'Count': 'value', 'Rate': 'value'}, #Column values are listed as values
}
```
Asking which part of the data model does the column heading relate to may seem redundant here as we explicitly ask 'what filter heading you would like?', in some case we need to know. Take the scenario below, the columns are now dates: 2018, 2017. There fore we need to know if the column heading is a date value or a normally values.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/sample_csv6.png)