### Create Correlation Heatmaps
Our data has over 50 columns. One way we can look for correlations between variables is by looking at the slope for each relationship. However, that would require us to make over 1000 graphs! Luckily, there is another way to to it. In this section we will use Seaborn (a python library) to produce correlation matrix heatmaps. This allows us to look at the relationships between many factors at once and specify which correlations we want to further investigate.

We will be manipulating the data a lot so let's assign the combined Dataset to a new pandas dataframe object for this section. Let's also create new DataFrames for strain-specific analysis:
```
# Reads in CSV file to a pandas DataFrame for manipulation:
df = pd.read_csv("/content/Combined_Data.csv", index_col=0)
list(df.columns)

# creates a single identifier specific to each pond within an experiment:
df['ExperimentPondID'] = df['ExperimentID.1'] + df['PondID']

# Create Datasets specific to each species based on 'StrainID' 
# As well as 'ALL' (all three species)
LRB = df.loc[df['StrainID_x'] == 'LRB-AZ-1201']
KA32 = df.loc[df['StrainID_x'] == 'KA32']
C046 = df.loc[df['StrainID_x']== 'C046']
ALL = df
```
Here, we created dataframes based on specific strains of algae using the .loc() function (pandas library). 
Even though we dropped some columns from the data when we merged the csv files, our dataframe is still very large. Run this block of code to see the list of columns
```
df.columns
```
As you can see, in addition to a large number of columns, we have certain columns that wouldn't make sense for a heat map and won't help us effictively sort the data such as 'WDir(deg)', 'TrackingID', and 'TreatmendID'. Let's trim down our data a little more:

```# Select columns to investigate.
col_list = ['Protein.AF', 'FAME.Lipids.AF', 'Carbohydrates.AF', 'Duration.days', 'time.between.harvests.days',
 'Harvest.Vol..L.', 'AFDW..g.', 'Depth.cm', 'pH_x', 'Temp.C', 'NO3.mg.L', 'P.mg.L', 'OD750', 'Temp.avg (C)',
 'Cond (mS.cm)', 'DO (mg.L)', 'DO (%sat)', 'Sal (g.L)', 'PAR (umol.m2.s)', 'AirTemp(C)', 'RH(%)',
 'GlobalLightEnergy(W.m2)', 'WindSpeed(km.hr)', 'Precip.tot(cm)']

# We will want to work with our original DataFrames later so we need to create
# heatmap-specific DataFrames...

# create dataFrame_fil variable for heatmaps ('df_fil' will be used for further 
# plots):
KA32_fil = KA32[col_list]
LRB_fil = LRB[col_list]
C046_fil = C046[col_list]
ALL_fil = ALL[col_list]
ALL_fil['StrainID'] = ALL['StrainID_x']
df_fil = df[col_list]

# ignore 'SettingWithCopyWarning'
```
Here, we created a 1D array of columns we wanted to investigate. By passing that 1D array into our dataframes, our dataframes only have the columns that we want to work with inside of them. 

Let's remember our focus: the cultivation of Algae for biofuels. In this dataset, FAMEs values are recorded under the 'FAME.lipids.AF' column which records the amount of Ash-Free FAMEs as a percentage of algae biomass. (Ash-Free specifies the amount of FAMEs that will not turn into ash when burned)

Now what we will do is create the correlation heatmaps that show the correlations between multiple different factors. 
```
#@title KA32 correlation heatmap

# Create correlation matrix using Pandas funtion .corr()
KA32_corr = KA32_fil.corr()

# Generate a mask for the top right so we only generate one correlation per 
# pair of factors.
mask = np.triu(np.ones_like(KA32_corr, dtype=np.bool))

# Set up figure using commands from matplot library
f, ax = plt.subplots(figsize=(11, 9))

# Generate custom color map
cmap = sns.diverging_palette(220, 10, as_cmap=True)

# Create figure using seaborn:
sns.heatmap(KA32_corr, mask=mask, cmap=cmap, vmax=.3, center=0, square=True, linewidths=.5, cbar_kws={"shrink": .5})
```
Here, we used the seaborn and matplotlib libraries to create our heatmap. Without these libraries, it would have been a pain to manually test over 1000 correlations. 

Each heatmap shows the strength of a correlation as a color gradient. Record any notable correlations for further investigation, paying special attention to 'FAME.lipids.AF'

Try to create your own heatmaps for the different strains. What line of code do you think you would change to make an LRB-AZ-1201 heatmap instead of a heatmap for KA32?

Write down answers to the following questions:
1. Which correlations are positive and which are negative?
2. Which correlations are consistent across Algal species? Which differ with each species?
Write down any significant correlations!

Move on to the next [step.](Raceway-Pond-Model,-Using-The-Data)