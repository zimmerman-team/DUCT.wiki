## Charts (test_charts.py)

### AFTER EACH TEST: The created chart is deleted.


### New line chart(test_line_chart):

1. Login

1. Press on add chart in the menu bar on the side

1. In the popup dialog select line chart and press submit

1. Press on an indicator category

1. Check two indicators from the list

1. Press “Plot Data”

   _Verify you are presented with a line chart with two lines on it that are the indicators you selected_

### New line chart step 2(test_line_chart_step_two):

1. Login

1. Press on add chart in the menu bar on the side

1. In the popup dialog select line chart and press submit

1. Press on an indicator category

1. Check two indicators from the list

1. Press “Plot Data”

1. Try adding an indicator for step 2

   _Verify the new indicators data is shown_

### New bar chart(test_bar_chart):

Login

1. Press on add chart in the menu bar on the side

1. In the popup dialog select bar chart and press submit

1. Press on an indicator category

1. Check two indicators from the list

1. Press “Plot Data”

   _Verify you can see at least two different colored bars, representing each indicator._

### New geomap(test_geomap):

1. Login

1. Press on add chart in the menu bar on the side

1. In the popup dialog select geomap and press submit

1. Press on an indicator category

1. Check two indicators from the list

1. Press “Plot Data”
 
   _Verify data associated with the country has been rendered on the geomap_

## Dashboard (test_dashboard.py)

### Chart item exists(test_chart_exists):

1. Login

1. Go into your dashboard

   _Verify you can see a chart item_



### Duplicate chart item(test_duplicate_chart):

1. Login

1. Go into your dashboard

1. Press the duplicate button

   _Verify that a new item with a similar name has appeared_

1. Delete the chart

### Rename chart item(test_rename_chart):

1. Login

1. Go into your dashboard

1. Press the edit button

1. Rename the chart

1. Go back to dashboard

   _Verify the name has been changed_

1. Rename the chart to its original name

### Delete chart item(test_delete_chart):

1. Login

1. Create chart

1. Go to your dashboard

1. Delete the previously created chart item.

   _Verify the deleted chart item is not seen in your dashboard_



### Make chart item public(test_publicate_chart):

1. Login

1. Go to your dashboard, and click on the items “lock” button

1. Go to team feed

   _Verify you can see your item in the team feed_

1. Go back to your dashboard, and click on the items “lock” button again.

## Team Feed (test_team_feed.py)

### Search for an item(test_search_freetext):

1. Login

1. Create a line chart with two indicators

1. Go to your dashboard and make it public

1. Go to team feed

1. Search for the recently created chart

   _Verify the chart previously created was found_



### Filter line chart items(test_filter_line_chart):

1. Login

1. Create a line chart with two indicators

1. Go to your dashboard and make it public

1. Go to team feed

1. Filter by line charts

   _Verify the chart previously created was found_



### Filter geomap items(test_filter_geomap):

1. Login

1. Create a geomap with two indicators

1. Go to your dashboard and make it public

1. Go to team feed

1. Filter by geomap

   _Verify the geomap previously created was found_



### Filter scatter plot items(test_filter_scatter_plot):

1. Login

1. Create a scatter plot with two indicators

1. Go to your dashboard and make it public

1. Go to team feed

1. Filter by scatter plot

   _Verify the scatter plot previously created was found_



Filter bar chart items(test_filter_bar_chart):

Login

Create a bar chart with two indicators

Go to your dashboard and make it public

Go to team feed

Filter by bar charts

Verify the chart previously created was found



Filter table items(test_filter_table):

Login

Create a table with two indicators

Go to your dashboard and make it public

Go to team feed

Filter by table

Verify the table previously created was found



Check if chart can be opned(test_chart_open_success):

Login

Create a line chart with two indicators

Go to your dashboard and make it public

Go to team feed

Open the previously created chart

Verify the chart has rendered correctly

Check if a chart is editable(test_chart_edit):

Login

Make your chart public

Go in to team feed

Open your chart

Verify that you cannot add any new indicators to the chart

Make your chart private
