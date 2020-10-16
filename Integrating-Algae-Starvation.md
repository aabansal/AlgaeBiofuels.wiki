## Understanding the Data
Before we jump into our data analysis, let's get a brief idea of what the dataset we're going to use in Part 2 is about.

The data used here comes from ISB, provided to us by our mentor Jake Valenzuela. Unlike the previously used raceway dataset, this data was collected in a controlled lab setting. So, although we have far fewer datapoints and trials (only two here, to be exact) we can expect our data to be much cleaner and much more accurate.

Two algae samples were tested for 96 hours each, during which they would go through three periods: **replete** (48hr), **starvation** (24hr), and **resupplementation** (24hr). These three periods represent the amount of nitrate supplied to the algae. In replete, the algae would be fed a sufficient amount of nitrate. In starvation, the algae would be starved of nitrate. And, in resupplementation, the algae would once again be fed a sufficient amount of nitrate. Over the course of the experiment, the algae would be regularly observed and variables such as biomass, cell count, and lipid yield would be recorded.

The algae strain used in the data is *Chlamydomonas reinhardtii* (CC-1690).

### Goals
1.   Visualize lipid and biomass changes based on NO3 starvation.
2.   Gather numerical insights about the change in lipid content based on the length and extremity of the starvation period.



### Guide to Variable Names

*   NR - Nile Red, a lipophilic stain used as a proxy for the amount of lipids in the sample.
*   QY - Quantum Yield, a proxy for the health of the algae.
*   OD - Optical Density, a proxy for the biomass of the algae.
*   Counts - Cell count for the sample.
*   BD or BODIPY - Another chemical compound used as a proxy to measure the amount of lipids.


## Loading Libraries & Data
Remember to create a new New Notebook before continuing.  
Like in Part 1, we will need to load all of the necessary Python libraries for data manipulation and visualization.
```
# Import necessary libraries.
import numpy as np
import pandas as pd
from sklearn import preprocessing
pd.plotting.register_matplotlib_converters()
import matplotlib.pyplot as plt
%matplotlib inline
import seaborn as sns
import scipy
print("Setup Complete")
```
Also like in Part 1, we need to import our data, and check that it is complete.
```
#Import Data and check that the data is not corrupt or damaged
src_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/All_Phenotype_Data_N_starvation.csv'
df = pd.read_csv(src_url)
df.head()
```

## Data Visualization
Below is a tool we built in Colab to visualize how the different variables recorded would change over the three starvation periods. We suggest you copy-paste this into Colab and see what you find; it isn't necessary to try and understand every part of the code here, as most of it is just sorting and visualizing the data, similar to Part 1. Record what you find about how the supplementation periods affect different variables.
```
#@title Graph Generator
Y = 'NR_Avg' #@param ["Counts_Avg", "QY_Avg", "OD680_Avg", "OD720_Avg", "NR_Avg", "Specific_NR", "BD_Avg", "Specific_BD", "mM_NO3", "mM_PO4", "mM_SO4"]
Set = 'A' #@param ["A", "B"]
Supplementation = 'All' #@param ["Replete", "Starvation", "Resupplementation", "All"]
Plot = 'Line' #@param ["Line", "Scatter"]

# Sort by Set
df_used = df.loc[df['Replicate'] == Set]
# Sort by Supplementation
if Supplementation != 'All':
  df_used = df_used.loc[df_used['Supplementation'] == Supplementation]
# Generate Plots
if Plot == 'Line':
  plt.figure(figsize=(10,6))
  ax = sns.lineplot(x=df_used['Hours'], y=df_used[Y], hue=df_used['Supplementation'])
  ax.set(title = Y + " vs. Time", xlabel='Time (H)', ylabel=Y)
elif Plot == 'Scatter':
  plt.figure(figsize=(10,6))
  ax = sns.scatterplot(x=df_used['Hours'], y=df_used[Y], hue=df_used['Supplementation'])
  ax.set(title = Y + " vs. Time", xlabel='Time (H)', ylabel=Y)
```

## Numerical Insights About Supplementation Periods

What is the slope of lipid accumulation during these periods? Changes in biomass?

Here, we used SciPy to run linear regressions of how the Nile Red(for lipids) and OD720(for biomass) changed over time to inform our NetLogo systems model. If you'd like to see the numbers for yourself, feel free to run this code in your Colab file.

```
df_replete = df.loc[df['Supplementation'] == 'Replete']
print('Replete:')
print(scipy.stats.linregress(df_replete['Hours']-48, df_replete['NR_Avg']))
print(scipy.stats.linregress(df_replete['Hours']-48, df_replete['OD720_Avg']))

df_starve = df.loc[df['Supplementation'] == 'Starvation']
print('Starvation:')
print(scipy.stats.linregress(df_starve['Hours']-48, df_starve['NR_Avg']))
print(scipy.stats.linregress(df_starve['Hours']-48, df_starve['OD720_Avg']))

df_resupp = df.loc[df['Supplementation'] == 'Starvation']
print('Resupplementation:')
print(scipy.stats.linregress(df_resupp['Hours']-48, df_resupp['NR_Avg']))
print(scipy.stats.linregress(df_resupp['Hours']-48, df_resupp['OD720_Avg']))

sns.regplot(x=df_replete['Hours'], y=df_replete['OD720_Avg'])
```

You are now ready to move on to the [models](NetLogo-Models) we built with our analysis of datasets.