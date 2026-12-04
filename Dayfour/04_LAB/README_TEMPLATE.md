# \# Week 12 Class 4 — Investigation

# 

# \## Analytical question

# 

# How do oil and water production change over time across individual wells, and what differences can be observed between RUN and DOWN operating conditions?

# 

# The investigation aims to identify production trends, operational interruptions and possible relationships between production measurements using time-series exploratory data analysis.

# 

# \## Data source, version and licence

# 

# The teaching dataset is:

# 

# `production\_operations\_case\_SYNTHETIC.csv`

# 

# Location: `Dayfour/03\_DATA/`

# 

# The dataset is synthetic and provided for educational purposes. It does not represent verified Volve field production or actual equipment failures.

# 

# The planned authentic data source for Project 1 is the Equinor Volve Field Data Set:

# 

# https://www.equinor.com/energy/volve-data-sharing

# 

# The authentic dataset will be checked for its available variables, version and licence before use.

# 

# \## Steps to reproduce

# 

# 1\. Clone or download the repository.

# 2\. Open the `Dayfour/04\_LAB/` directory.

# 3\. Install the required packages:

# 

# &#x20;  `python -m pip install -r requirements.txt`

# 

# 4\. Open `Class4\_Energy\_EDA\_STARTER.ipynb` in Jupyter Notebook or VS Code.

# 5\. Run the notebook cells in order.

# 6\. Review the data validation results, individual well trend plots, RUN/DOWN comparison and per-well summaries.

# 

# \## Evidence-backed findings

# 

# 1\. In the first five records for W-ALPHA, oil production ranged from 935.36 to 956.86 barrels per day, showing daily variation.

# 

# 2\. In the first five records for W-ALPHA, water production ranged from 90.04 to 126.67 barrels per day, showing variation in daily water production.

# 

# 3\. The dataset contains both RUN and DOWN operating statuses. Comparing their production measurements provides a way to investigate differences between operating conditions. This comparison does not establish causation.

# 

# \## Limitations and alternative explanations

# 

# 1\. The dataset is synthetic, so its findings cannot be treated as actual field performance or verified operational failures.

# 

# 2\. Production changes may be influenced by several operational factors. The available dataset does not establish the causes of these changes or prove that operating status caused them.

# 

# The first five records alone are not sufficient to represent the complete production trends. Full-period results should be interpreted using the notebook's summary statistics and plots.

# 

# \## AWS scenario reflection

# 

# Time-series operational data can be stored and processed in an AWS data lake. Amazon S3 can store raw production data, while suitable data-processing tools can support cleaning, transformation and analysis

