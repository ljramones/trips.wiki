## What Trips will do and how to do it.

## Getting started:

### Import a Dataset and Plot some Stars
### Change preferences like colors, etc. 
### Querying a dataset to select some stars 
### Viewing stars in a table and editing star information 

Main Screen: 
![alt text](https://github.com/ljramones/trips/blob/develop/assets/1MainScreenStart.png "Main Screen")

### Application Preferences
Most of the plot items can be toggled through this drop down menu or the tool baf
![alt text](https://github.com/ljramones/trips/blob/develop/assets/1.4SelectingPreferences.png "Main Screen")

Selecting application preferences is a general non data specific screen
![alt text](https://github.com/ljramones/trips/blob/develop/assets/1.5ApplicationPreferencesDialog.png "Main Screen")

### Loading a Data set into the Database

Select the Data Manager
![alt text](https://github.com/ljramones/trips/blob/develop/assets/2SelectDataManager.png "Select Data Manager")

The Data Manager
![alt text](https://github.com/ljramones/trips/blob/develop/assets/3DataManager.png "Data Manager")

Add A Dataset
![alt text](https://github.com/ljramones/trips/blob/develop/assets/4AddDataSet.png "Add a dataset")

Fill out description, select format and chose file
![alt text](https://github.com/ljramones/trips/blob/develop/assets/5FillOutSelectFormat.png "Choose set")

Select File
![alt text](https://github.com/ljramones/trips/blob/develop/assets/6SelectFile_Mac.png "Select File")

Dataset in Data Manager
![alt text](https://github.com/ljramones/trips/blob/develop/assets/7AfterLoaded.png "File loaded")

Selecting a Data set context
![alt text](https://github.com/ljramones/trips/blob/develop/assets/8.5SelectDataSetContext.png "Set dataset context")

Dataset in side panel
![alt text](https://github.com/ljramones/trips/blob/develop/assets/8DataSetInSidePanel.png "After loaded")

Functions from Dataset side panel
![alt text](https://github.com/ljramones/trips/blob/develop/assets/8.6DatasetPanelFunctions.png "Functions from Dataset")


### Plotting and Displaying data

Plotting menu
![alt text](https://github.com/ljramones/trips/blob/develop/assets/9PlotStars.png "Plot Menu")

If there was no dataset selected as current context then you will be asked for one
![alt text](https://github.com/ljramones/trips/blob/develop/assets/10SelectDataSetToPlot.png "Selection")

Notification of plot
![alt text](https://github.com/ljramones/trips/blob/develop/assets/11PlotNotification.png "Notification")

Plot of data selected
![alt text](https://github.com/ljramones/trips/blob/develop/assets/11.5PlotNotification.png "Plot View")

Zooming in and out on a plot
![alt text](https://github.com/ljramones/trips/blob/develop/assets/12ZoomInOnPlot.png "Plot zoom")

Mouse selection of a star
![alt text](https://github.com/ljramones/trips/blob/develop/assets/13MouseHoverSelect.png "Mouse selection")

Stellar Properties
Selecting a star in the list view or form the menu above by selecting properties which show all the properties of that star
![alt text](https://github.com/ljramones/trips/blob/develop/assets/14StellarProperties.png "Properties")

### Querying Stars
Generating a Query on a data set
![alt text](https://github.com/ljramones/trips/blob/develop/assets/15QueryDialog.png "Query")

Dataset Description
![alt text](https://github.com/ljramones/trips/blob/develop/assets/16DataSetDescribe.png "Describe a dataset")

Composite Data View
![alt text](https://github.com/ljramones/trips/blob/develop/assets/17CompositePlotQueryView.png "Composite Plot and Edit Views")

View/Edit table data
![alt text](https://github.com/ljramones/trips/blob/develop/assets/18ViewEditData.png "View/Edit data")

Edit of Delete of data rows
![alt text](https://github.com/ljramones/trips/blob/develop/assets/19EditDelete.png "edit/delete")

Update Stellar Object
![alt text](https://github.com/ljramones/trips/blob/develop/assets/20EditStar.png "Update Stellar Object")

### General Plotting and Star Maintenance
Add Notes to a star on the plot
![alt text](https://github.com/ljramones/trips/blob/develop/assets/21AddNotesToStar.png "Add notes to a star")

Edit a Star Entry
![alt text](https://github.com/ljramones/trips/blob/develop/assets/22EditaStarEntry.png "Edit a Star Entry")

The Edit can be actioned from the side panel list view by bringing up a context menu
![alt text](https://github.com/ljramones/trips/blob/develop/assets/23StarListContextMenu.png "Context Menu actions, Edit and Recenter")

Selecting edit brings up the edit dialog above

Recentering on a star
![alt text](https://github.com/ljramones/trips/blob/develop/assets/23StarListContextMenu.png "Context Menu actions, Edit and Recenter")

Recenter selection
![alt text](https://github.com/ljramones/trips/blob/develop/assets/24RecenterSelection.png "Recenter")

Recenter Result
Generally, this does a query on the stars with the same radius view as already selected. 
Often it means we may have less or more stars in the view.
The new center star will be enclosed in a box and slowly rotate to show that it is at the center of a new plot
![alt text](https://github.com/ljramones/trips/blob/develop/assets/25RecenterResult.png "Recenter")

### Routes

In this  first iteration, we only support manually created routes, but in later versions, this will be done either
1) automatically
2) with heuristics

Starting a route
![alt text](https://github.com/ljramones/trips/blob/develop/assets/26StartRoute.png "Start a route")

Identifying the route
![alt text](https://github.com/ljramones/trips/blob/develop/assets/27IdentifyRoute.png "Identify a route")

Selecting the next route segment
Connecting route segments is through the continue function
![alt text](https://github.com/ljramones/trips/blob/develop/assets/28NextRoute1.png "Next route segment")

Finishing a route
After you have lonked multiple segments, you select finish, which saves the route to the database for that dataset
![alt text](https://github.com/ljramones/trips/blob/develop/assets/29FinishingRoute.png "Finishing the route")

After which the complete route will be displayed in the 3D plot
![alt text](https://github.com/ljramones/trips/blob/develop/assets/30CompleteRoute.png "Complete Route")
