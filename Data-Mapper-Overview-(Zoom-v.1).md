## Step 1
![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image1.png)

The first step is to provide meta data for the desired file.

* Title: The file can be given a title to identify it, this title should be unique but is not enforced by the application. 
* Description: Text describing what this data-set contains.
* Authorise file: Is the file authorised for all users to use or only admin users.
* Tags: Pieces of text that could be used to categorise or filter data-sets.
* Add source: Add a source for the file if it does not exist already. The source will be stored, and ready for selection.
* Source of file: Where did the data-set come from? What organisation provided the data? Stored sourced can be selected through this drop-down menu. 
* Upload file: The actual upload of a file. Errors will be given here if file is not in CSV, has malformed columns or blank lines in data set.

All fields are mandatory with the exception of tags. Once all fields have been filled the next step button will be highlighted green.

## Step 2
![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image2.png)

* count : how many values.
* mean : mean value.
* std : standard deviation value.
* min : minimum value.
* 25% : 25% of the values are below this value.
* 50% : 50% of the values are below this value.
* 75% : 75% of the values are below this value.
* max : maximum value.

For Categoric (Text) values:

* count : how many values.
* unique : how many unique values.
* top : the most frequent values.
* freq : maximum frequency.

Data types are explicitly indicated in the "Data Types" column. Here, for each feature is indicated the percentage of text and numeric values. Moreover, Zoom is able to detect stored data in the new file upload: for example it recognizes if a value corresponds to a country name or a country iso-code.

Finally, the "Number of Blank Cells" indicates the number of null values per feature.

## Step 3
![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image3.png)

This secton allows the user to refine the dataset. This goal is accompished through two functionalities: "Find & Replace" and "Filter Errors".

Find & Replace

First of all, the user must switch this on using the toggle. Then the user can select the column to be filtered and write the filtering value above the find button, and click the find button. The written text must correspond entirely to the value listed in the table: if the user looks for a substring of the value, no result will be returned. If the value is written correctly, only the rows containing the value will be displayed. This text can then be replaced by the user through the "replace" option and the text will be replaced by the value displayed in the replace text box.

Filter Errors

This functionality detect inconsintencies in a feature values. For example, it points out the presence of a categoric entry if most of the other values are numeric. Furthermore, it points out text which does not correspond to any country, if the other vaues listed for that feature are countries.

Missing value are highlighted with a red "Nan" label. However, the "Filter Error" functionality doesn't show the missing value as an error.

## Step 4

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image4.png)

In order to plot data in the right way, Zoom ask the user to link the feature listed in the uploaded dataset to the Zoom data model. In this way Zoom can detect if the attribute is:

* indicator: the name of the indicator.
* indicator category: a category (i.e. categoric value) which can be treated as a filter, such as sex, age, income..
* unit of measure: the unit of measure of the indicator (percentage, kilograms, kilometers, etc.).
* country: if the indicator value is referred to a country, which column specify it.
* date value: if the indicator value is referred to a certain period, which column specify it.
* source: source of the indicator.
* measure value: the numeric value expressed by the indicator.
* other.

Each column name can also represent additional information that can be stored within ZOOM data model.
In our case the "Time Period" column has years as values, so it is mapped as a "date value". Sometimes, a certain year appears as a column name, with "measure value" as values. Thus, this column must be associated both with "measure value" and "date value". like here:

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image5.png)

A similar example can be represented by an "indicator category". Usually a "sex" column have "Female" and "Male" as values but sometimes the column name already contains these values, like "sex:m" and "sex:f", indicating a "measure value" on each row. In this case, these columns must be tagged both as "indicator category" and "measure value", because the column heading can be treated as a dataset filter.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image6.png)

However, the system still akss to the user to make  a choice between date_value and measure_value, for the columns that indcate years.

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image7.png)

Every section of the data model can only be mapped to one column with the exception of the measure value, indicator category and date value fields. These can be mapped mulitple times if the date or indicator category is set as the heading of the column. Indicator category is the only section of the data model that can have multiple columns mapped to only the indicator category. This can occur when an indicator has muliple categories such as age and sex where a columns in the file is given for each.



There is second phase of this step that is activated if there is missing information or information that needs clarification:

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image8.png)![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image9.png)![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image10.png)![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image11.png)![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image12.png)

Here is asked the user to:

* indicate a date if no date value is selected.
* indicate a unit of measure if no measure value is selected.
* write an indicator value, if no column contains it.
* indicate a country, if no country is selected.
* indicate a indicator category if no indicator category given within the file. Here a value attribute must be entered. If no values are applicable, the "default" category is set.
* if the user associated more than one tag to a column heading a realationship mapping window is displayed: it forces the user to indicate what part of the data model the file heading is realted to.

The user selects next step to begin the mapping. If the mapping is unsuccessful then it will display a table pop-up that will warn if any of the following occured:

→ more than two columns heading mapped as country.

→ needs plotting value to be mapped to at least one column file.

→ if the data type of column does not match the data type if selected field in data model.

souce and other tags are not mandatory.

## Step 5

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/datamapper_image13.png)

Last step displays a confirmation of the dataset upload. Then the user has three choices: add another file, overview the datasets already uploaded, or create a chart.