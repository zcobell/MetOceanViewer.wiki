## Adding Data

* To add data to be plotted, click the button that is labeled _Add New Row_. A dialog will appear that will allow you to:

  1. Select a file to plot
    * In the case of an ADCIRC ASCII or netCDF file, you will need to select the ADCIRC cold start date so that the correct time reference can be generated. For an ASCII ADCIRC file, you will also need to define a station file.  
  2. Select the label to be used to identify the series
  3. Define a unit conversion factor 
  4. Adjust the data series forward or backward in time (Time adjustment)  
  5. Add a constant value to the series (y-adjust)  

* If you'd like to limit the data that is plotted, you can select the date range of your choice in the _Select x-axis range_ group. By default, the range will be adjusted to the data.  
* You can force the range used in the y-axis to a specified range by using the _Select y-axis range_ group. By default, the range will be adjusted to the data.  
* Finally, you can adjust some of the markup shown on the plot in the _General Options_ group.
* Once all options are set, press the _Process Data_ button.

## Plotting Data  
* To plot the data, select a station marker on the map.
* Press either the _Plot Station_ button or press the Enter/Return key.
* You can zoom in on a specific area of data by clicking and dragging a box on the plot

##Saving Plots
When saving the plots of the data, two options are provided. 

1. Select the button in the lower portion of the screen that says _Save Map and Chart_. This will save both the Google Map and plotted data in JPEG format
2. Select button shown as three horizontal lines in the upper right corner of the plot. This will send a plotting request to the HighCharts server and return a high quality PNG image. Note that extremely large amounts of data may be rejected from the HighCharts server.

##Saving Data
Data may be saved to the hard drive by selecting the _Save Data_ button in the lower left corner of the screen. A drop down box will allow the user to select either IMEDS or CSV formatted output.