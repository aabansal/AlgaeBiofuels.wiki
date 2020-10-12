# Goals
1.   Visualize lipid and biomass changes based on NO3 starvation.
2.   Gather numerical insights about the change in lipid content based on the length and extremity of the starvation period.

The algae strain used in the data is *Chlamydomonas reinhardtii* (CC-1690).

### Guide to Variable Names

*   NR - Nile Red, a lipophilic stain used as a proxy for the amount of lipids in the sample.
*   QY - Quantum Yield, a proxy for the health of the algae.
*   OD - Optical Density, a proxy for the biomass of the algae.
*   Counts - Cell count for the sample.
*   BD or BODIPY - Another chemical compound used as a proxy to measure the amount of lipids.


## Loading Libraries & Data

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

```
#Import Data and check that the data is not corrupt or damaged
src_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/All_Phenotype_Data_N_starvation.csv'
df = pd.read_csv(src_url)
df.head()
```

## Data Visualization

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

### These slopes will be used to help inform our systems model in NetLogo.

You are now ready to move on to [part 3.](NetLogo-Models)