## ZOOM Data Model v. 1

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/dataModel_image.png)

Zoom data model is highly based on indicators related to different countries. Indicators can refer to different sectors, such as economy, healthy, demography, development, etc. Each indicator tries to describe the situation of a country under these different sectors.

Thus, Zoom is able to map and recognize the updated datasets which provide information about a certain indicator value for a certain country in a certain time.

The data model maps for each Indicator Data Point (each row of these datasets) the following information:

* Date value
* Country
* Measure value
* Unit of measure
* Indicator category

The Indicator Category describe with further information the data point. For example, the sex, the age or the income of the population to which the measure value is referred to, these are all indicator categories. Each of these categories usually represent a column of the dataset.

| Indicator     | Data Value    | Country     | Measure Value | Unit of Measure   | Sex  | Age | Income |
| ------------- |:-------------:| --------:   |--------------:|------------------:|----: |----:|-------:|
| Healthy       | 2006          | Netherlands | 70            | percentage        | Male | 30+ | low    |
| Healthy       | 2006          | Netherlands | 70            | percentage        | Male | 30+ | high   |

In this data model the user must make a decision between each of these categories. In order to filter the information, the user’s path in data plotting is the following:

![](https://github.com/zimmerman-zimmerman/DUCT/blob/develop/wiki_folder/image/dataModel_image2.png)

Sex → Age → Income

Metadata

These are the following metadata, provided by the user during the file uploading and stored:

* Title: name of the dataset
* Description
* Tags - stored in another table
* Data source - stored in another table
* In progress: if the status is equal to 5 (last step) it is true
* File
* File name: name of the uploaded file
* Created: when the file was uploaded
* Modified: when the file was modified
* Status: which step was reached in data mapping process
* Authorised: if yes, everybody can access the dataset, if no, only the owner.
* Mapping used: is the mapping that was used to map that file

An Id is automatically assigned to the file. Each Indicator data point contained inside the file is connected through this Id to the metadata table.



Pros

This mechanism avoids unexpected aggregation of data. For example, a given dataset may have under the attribute “age” the following values: 0-15, 15-30, 30-50, 50+, all. If the user doesn’t take a decision, all these data are plotted, and the returned chart displays the double of the actual data, because all the values are aggregated, summed.

Furthermore in World Bank data, indicators are actually treated as Indicator Categories: if the user wouldn’t choose a specific indicator, but he decides instead to plot a generic “Health” indicator, the resulting aggregation could be wrong: Indicator expressed in percentage and others expressed in USD, for example could be summed.




Cons

Since the Indicator Category values can be explored only passing through the tree diagram shown, the user cannot plot data regarding for example both male and female, unless the uploaded dataset explicitly contains this aggregated value.

