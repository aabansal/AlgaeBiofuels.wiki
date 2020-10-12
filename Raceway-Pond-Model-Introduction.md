# Raceway Pond Data
For this project, we used a data set from a study conducted by *The Algae Testbed Public-Private Partnership (ATP-3)* that measured several different factors to see how they affected lipid production in algae.  This study was an observational study done over multiple years in multiple different locations "with the goal of investigating open pond algae cultivation across different geographic, climatic, seasonal, and operational conditions"  (Knoshaug).  Aside from the fact that it was not a controlled environment, there were many missing values and a lot of calibration issues when taking the measurements. While it was accurate, we knew it would be a lot of work to break it apart and convert it into a format that would be easy to read and to work with.

As a reference, this is the [research presentation page](https://www.nature.com/articles/sdata2018267) for the original study **(you do not need to read the entire article to complete this activity)**.

### Getting Started
Now we will walk you through the process we went through to analyze the data.

We analyzed our data using Google Colab. Google Colab is a free jupyter notebook environment that runs entirely in the cloud. To get started, go to http://colab.research.google.com and open your own notebook by clicking New Notebook.

### Loading Libraries and data
The first thing you will want to do is import the necessary libraries to get started. In any data analysis project in python, you will almost always need to use numpy (a library used for working with arrays), pandas (a library used for working with csv files), and matplotlib or seaborn (libraries used for data visualization). sklearn and scipy are two libraries that we used because we needed certain functions from those libraries.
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
Copy the above block of code into your own Colab file. After running the cell, the necessary libraries should be imported and ready for use.
Next, we will need to get our data. One advantage of Google Colab is that we can pull the data straight from Github. 
```
# import file urls from github:
composition_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/ATP3-UFS-Composition.csv'
instrumentation_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/ATP3-UFS-Instrumentation-daily.csv'
weather_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/ATP3-UFS-Weather-daily.csv'
input_url = 'https://raw.githubusercontent.com/aabansal/AlgaeBiofuels/master/data/raw/ATP3-UFS-SummaryCombinedData.csv'
```
Move on to the next [step.](Raceway-Pond-Model,-Merging-CSV-Files)