### Generating the Averages Dataframe
Because many of the expected correlations weren't showing up with the raw data, we figured that the effects couldn't be seen between certain variables(Lipids vs. NO3, Temperature vs. NO3) because of time. So, we took the averages for the data of each experiment run in each pond to see if we could account for the overall trends over time.
```
df = df.rename(columns={'StrainID_x' : 'StrainID'})
df['ExperimentPondID'] = df['ExperimentID.1'] + df['PondID']
df.sort_values(by='ExperimentPondID')
experiments_list = df['ExperimentPondID'].unique()
average_data = pd.DataFrame({'ExperimentPondID':experiments_list})
column_names = list(df_fil.columns.values)
for c in column_names:
  avg_list = []
  for e in experiments_list:
    avg_list.append(df.loc[df['ExperimentPondID'] == e][c].mean())
  average_data[c] = avg_list

strains_list = []
for e in experiments_list:
  strains_list.append(df.loc[df['ExperimentPondID'] == e]['StrainID_y'].unique()[0])
average_data['StrainID'] = strains_list
average_data.head()
```
Since we couldn't find a python library that did this for us, we had to do it ourselves. A word of advice when coding: before trying to do something yourself, look online to see if someone has done it for you. 
### Data Exploration Through Visualization
Now that we have made the correlation heatmaps, we can investigate the correlations further in depth. Google Colab allows us to make graphs through forms that we can initialize with code.
```
#@title Graph Generator { run: "auto" }
X = 'NO3.mg.L' #@param ['Protein.AF', 'FAME.Lipids.AF', 'Carbohydrates.AF', 'Duration.days', 'time.between.harvests.days', 'Harvest.Vol..L.', 'AFDW..g.', 'Depth.cm', 'pH_x', 'Temp.C', 'NO3.mg.L', 'P.mg.L', 'OD750', 'Temp.avg (C)', 'Cond (mS.cm)', 'DO (mg.L)', 'DO (%sat)', 'Sal (g.L)', 'PAR (umol.m2.s)', 'AirTemp(C)', 'RH(%)', 'GlobalLightEnergy(W.m2)', 'WindSpeed(km.hr)', 'WDir(deg)', 'Precip.tot(cm)']
Y = 'FAME.Lipids.AF' #@param ['Protein.AF', 'FAME.Lipids.AF', 'Carbohydrates.AF', 'Duration.days', 'time.between.harvests.days', 'Harvest.Vol..L.', 'AFDW..g.', 'Depth.cm', 'pH_x', 'Temp.C', 'NO3.mg.L', 'P.mg.L', 'OD750', 'Temp.avg (C)', 'Cond (mS.cm)', 'DO (mg.L)', 'DO (%sat)', 'Sal (g.L)', 'PAR (umol.m2.s)', 'AirTemp(C)', 'RH(%)', 'GlobalLightEnergy(W.m2)', 'WindSpeed(km.hr)', 'WDir(deg)', 'Precip.tot(cm)']
Species = "All Species" #@param ["Nannochloropsis oceanica (KA32)", "Chlorella vulgaris (LRB-AZ-1201)", "Desmodesmus subspicatus (C046)", "All Species"]
Dataset = "Averages" #@param ["Averages", "Raw Data"]
Hue = "StrainID" #@param ["StrainID", "No Hue"]
Plot = "Scatter" #@param ["Regression", "Scatter"]
Standard_Origin = False #@param {type:"boolean"}

df_used = pd.DataFrame()

# Dataset Sort
if Dataset == 'Averages':
  df_used = average_data
  xtitle = X+'.avg'
  ytitle = Y+'.avg'
elif Dataset == 'Raw Data':
  df_used = combined_data
  xtitle = X
  ytitle = Y

# Strain Sort
if Species == 'Nannochloropsis oceanica (KA32)':
  df_used = df_used.loc[df_used['StrainID'] == 'KA32']
elif Species == 'Chlorella vulgaris (LRB-AZ-1201)':
  df_used = df_used.loc[df_used['StrainID'] == 'LRB-AZ-1201']
elif Species == 'Desmodesmus subspicatus (C046)':
  df_used = df_used.loc[df_used['StrainID'] == 'C046']
elif Species == 'All Species':
  df_used = df_used

# Plot the Data
if Plot == 'Regression' and Hue == 'StrainID':
  sns.lmplot(x=X, y=Y, data=df_used, hue='StrainID', size=7)
  ax = plt.gca()
  ax.set(title=xtitle + ' vs. ' + ytitle, xlabel=xtitle, ylabel=ytitle)
elif Plot == 'Regression' and Hue == 'No Hue':
  sns.lmplot(x=X, y=Y, data=df_used, size=7)
  ax = plt.gca()
  ax.set(title=xtitle + ' vs. ' + ytitle, xlabel=xtitle, ylabel=ytitle)
elif Plot == 'Scatter' and Hue == 'StrainID':
  plt.figure(figsize=(8,8))
  ax = sns.scatterplot(x=X, y=Y, data=df_used, hue='StrainID')
  ax.set(title = xtitle + ' vs. ' + ytitle, xlabel=xtitle, ylabel=ytitle)
elif Plot == 'Scatter' and Hue == 'No Hue':
  plt.figure(figsize=(8,8))
  ax = sns.scatterplot(x=X, y=Y, data=df_used)
  ax.set(title = xtitle + ' vs. ' + ytitle, xlabel=xtitle, ylabel=ytitle)
if Standard_Origin == True:
  ax.set(ylim=(0, None), xlim=(0, None))

# Generate Linear Regression Equation
print('Regression:')
print(scipy.stats.linregress(df_used[X], df_used[Y]))
```
Don't be overwhelmed by the amount of code that is here. Most of the code is repetitive and needed to implement the forms feature. The notable libraries we used were seaborn (to make the graphs) and scipy (to print out the linear regression numbers)

Look at the notable correlations and write them down. 

Congratulations! You are done with this part of the tutorial. This part took the longest because of how much work we had to do cleaning up the data. The next part of the tutorial involves lab data, which is much cleaner and controlled than real world data. 

You are now ready to move on to the next [dataset anaylsis.](Integrating-Algae-Starvation)