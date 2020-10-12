### Merging CSV Files
For this analysis, we want to look at a multitude of factors in relation to algae cultivation. Specifically, we want to look at the production of usable Fatty Acid Methyl Esters (FAMEs), a type of lipid within the algae, for biofuel production.

The original dataset has different CSV files for each part of the dataset. For example, data relating to the biological composition of the algae (including FAME production) is saved as 'ATP3-UFS-Composition.csv'. Harvest data is kept in the 'ATP3-UFS-SummaryCombinedData.csv' file. Weather and Instrumentation data are kept in the 'ATP3-UFS-Instrumentation-daily.csv'and 'ATP3-UFS-Weather-daily.csv' files respectively. We need to combine these files into one CSV in order to compare the factors that we are interested in.

(For more background information on the dataset, visit the [research presentation page](https://www.nature.com/articles/sdata2018267) . The original Kaggle notebook containing all CSV files can be found [here.](https://www.kaggle.com/stargarden/the-algae-testbed-publicprivate-partnership-atp3))
```# Import the CSV files as DataFrames (a type of two-dimensional data structure that we imported with the Pandas library)
composition_data = pd.read_csv(composition_url, index_col=0, parse_dates=['DATETIME'])
input_data = pd.read_csv(input_url, index_col=0, parse_dates=['DateTime'])
instrumentation_data = pd.read_csv(instrumentation_url, index_col = 0, parse_dates=['Date'])
weather_data = pd.read_csv(weather_url, index_col = 0, parse_dates=['Date'])
```
Here, we are using the function pd.read_csv (from the Pandas library) to convert the CSV files into 2 dimensional dataframes that we can work with in Python.
```
# Clean the Harvest Data
input_data= input_data[input_data['Analytical.Sample.ID'].notna()]
```

```
# We are going to start by merging Composition and harvest data
# First, let's prep the DataFrames for merging by setting the row index to a shared identifier: 'Analytical.Sample.ID' 
composition_data = composition_data.set_index("Analytical.Sample.ID")
input_data = input_data.set_index("Analytical.Sample.ID")
```

```
# Merge files into new DataFrame "combined_data"
combined_data = composition_data.merge(input_data)
```
Here, we first dropped the rows that had NA values in the 'Analytical.Sample.ID' column, then we set the row index to 'Analytical.Sample.ID', then we finished by merging the files into a new dataframe using the .merge() function (Pandas library)
```
# Clean up redundant and unnecessary columns
pd.DataFrame.drop_duplicates(combined_data)
combined_data = combined_data.drop(['NH4.mg.L', 'NH4.PCT.RSD', 'crash', 'Comments', 'OD680', 'OD680.PCT.RSD',
                                         'NO3.supplied.g', 'NO3.utilized.g', 'NO3.efficiency..', 'NH4.supplied.g',	'NH4.utilized.g',
                                         'NH4.efficiency..', 'P.supplied.g',	'P.utilized.g',	'P.efficiency..', 'mg.AFDW_mol.PAR.input',
                                         'mg.AFDW_kW.GLE.input'], axis=1).rename(columns={'DATETIME': 'Date'})

# Prepare other DataFrames for Merging by converting the datatype for the 'Date' column into dateTime
combined_data['Date'] = pd.to_datetime(combined_data['Date'], format='%d%b%Y')
combined_data['Date'] = combined_data['Date'].dt.date
instrumentation_data['Date'] = pd.to_datetime(instrumentation_data['Date'], format='%d%b%Y')
weather_data['Date'] = pd.to_datetime(weather_data['Date'], format='%d%b%Y')

# Rename SiteID column and re-index DataFrames 
combined_data['SiteID2'] = combined_data['SiteID']
combined_data = combined_data.set_index(['SiteID', 'PondID', 'Date'])
instrumentation_data = instrumentation_data.set_index(['SiteID', 'Date'])

#Merge the Data
mid_merge = instrumentation_data.merge(weather_data, left_index=True, right_on=['SiteID', 'Date'])
combined_data = combined_data.merge(mid_merge, left_index=True, right_on=['SiteID', 'PondID', 'Date'])

#export newly combined csv to google colab file repository
combined_data.to_csv("/content/Combined_Data.csv")
```
Next, we cleaned up the data so it would be easier to work with. We removed the columns that were not needed using the .drop() function (pandas library), we prepped the dataframes for merging by converting values from 'Date' (which was previously a string) into datetime objects using the .to_datetime() function (pandas library). Then, we renamed a column so that the .merge() function would recognize the shared column between the two dataframes. Lastly, we merged the dataframes then exported the dataframe to a CSV file. 
Now that we have finished cleaning our data, Our workspace is almost set up to begin working with the data. Run this block of code to preview the data.
```
combined_data.head()
```
Now that is a lot of data. And it is only 5 rows of the DataFrame (which is over 2,000 rows long). There are also have 57 columns. Some of these columns are identifiers such as 'StrainID', 'SiteID', 'PondID', and 'Experiment ID' that helped us sort the data. Some other columns include data that is useful to us: 'Temp.C', 'pH_x', and 'RH(%)' which are measurements taken of Temperature, pH, and relative humidity respectively.

Something that you may have noticed is that some of the columns have NA values. This is bound to happen when we combine files because of the frequency with which certain measurements are taken. For example, columns from our 'input_data' include harvest data which can only be measured on days that the Algae was harvested. When we combine this type of data with 'Weather_data', which is taken daily, we will end up with some empty datapoints.

The following sections will work at making this data more understandable and accessible for analysis.

Move on to the next [step.](Raceway-Pond-Model,-Creating-Correlation-Heatmaps)