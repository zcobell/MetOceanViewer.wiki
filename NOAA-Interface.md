##Introduction
The interface to the NOAA data is not dissimilar from the interface found on the NOAA CO-OPS website, however, the code can perform two additional functions: 

1. Data download can occur for a time period greater than 31 days
2. Data can be saved in either IMEDS or CSV format

The data locations displayed on the map are retrieved from a Google Fusion table. This allows large quantities of points to be displayed without the interface getting bogged down.

##Navigation
Navigation of the map is provided via the combo box at the lower left corner of the screen. This combo box can parse addresses, location names, points of interest, or just about anything you'd ask from a Google Maps query. A selection list of U.S. states is provided for convenience. 

##Retrieving Data
Retrieving data is fairly simple. 

1. Select a location on the map
2. Enter the date range for which you'd like to retrieve data
3. Select the NOAA product you'd like to retrieve. Note that some products are not available at all stations.
4. Select the units and datum for the specified product. Note that some datums are not available at all stations. An error will be displayed if a product is not available. 
5. Press "Plot" or the Enter/Return key to begin the data retrieval  
6. Once the plot has been generated, you may choose to zoom in on a specific area of the plot by clicking and dragging the mouse over the plot

##Saving Plots
When saving the plots of the data, two options are provided. 

1. Select the button in the lower portion of the screen that says "Save Map and Chart". This will save both the Google Map and plotted data in JPEG format
2. Select button shown as three horizontal lines in the upper right corner of the plot. This will send a plotting request to the HighCharts server and return a high quality PNG image. Note that extremely large amounts of data may be rejected from the HighCharts server.

##Saving Data
Data may be saved to the hard drive by selecting the "Save Data" button in the lower left corner of the screen. A drop down box will allow the user to select either IMEDS or CSV formatted output.