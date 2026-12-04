# \# Project 1 — Well Performance / NPT Dashboard: kickoff charter

# 

# \*\*Operational decision and target user:\*\*

# 

# The dashboard will help production engineers and field supervisors monitor well performance, identify production changes and understand possible operational interruptions. It will support decisions about which wells may need further investigation.

# 

# \*\*Three investigable questions:\*\*

# 

# 1\. How does daily oil production change over time for each well?

# 2\. Which wells experience the highest number of non-producing or downtime periods, where reliable operating-status data is available?

# 3\. Is there an observable relationship between oil production and water production across wells?

# 

# \*\*Data source and licence (link, version, download date):\*\*

# 

# The planned authentic data source is the Equinor Volve Field Data Set.

# 

# Source: https://www.equinor.com/energy/volve-data-sharing

# 

# The current Class 4 teaching dataset is synthetic and is used only for practice. The authentic Volve data will be downloaded and checked before analysis. The download date and dataset version will be recorded after obtaining the data. The published licence and attribution requirements will be followed.

# 

# \*\*Required variables and units:\*\*

# 

# \- Date — date of measurement

# \- Well identifier — well identification

# \- Oil production — barrels per day (bbl/day), if available

# \- Water production — barrels per day (bbl/day), if available

# \- Gas production — standard cubic feet per day or the source-provided unit, if available

# \- Operating hours — hours, if available

# \- Downtime duration — hours, if available

# \- Operating status — operating condition, if available

# 

# \*\*Data quality / alignment checks:\*\*

# 

# \- Check missing values and duplicate records.

# \- Confirm that each well and date combination is correctly identified.

# \- Check measurement units and data types.

# \- Check date formats and time intervals.

# \- Identify unusual values and possible outliers.

# \- Confirm that production and operational records align correctly by well and time.

# 

# \*\*NPT/failure taxonomy and ground-truth availability:\*\*

# 

# NPT means Non-Productive Time. It refers to time when operations are interrupted or delayed and productive work is not being carried out.

# 

# Possible categories include equipment failure, maintenance, operational delays and unplanned shutdowns. These categories will only be used when supported by authentic operational records.

# 

# The availability of verified failure records and NPT classifications in the selected Volve data will be checked before analysis. Synthetic event notes will not be treated as verified field failures.

# 

# \*\*Two candidate KPIs and their exact definitions:\*\*

# 

# 1\. \*\*Average Daily Oil Production:\*\* Total recorded oil production divided by the number of valid production days for a well, measured in barrels per day.

# 

# 2\. \*\*Downtime Percentage:\*\* Total verified downtime hours divided by total scheduled operating hours, multiplied by 100.

# 

# &#x20;  Downtime Percentage = (Downtime Hours / Scheduled Hours) × 100

# 

# Both KPIs will only be calculated when the required authentic data is available.

# 

# \*\*Constraints, risks and what cannot yet be concluded:\*\*

# 

# \- The teaching dataset is synthetic and does not represent verified field performance.

# \- The authentic Volve data may not contain every required operational variable.

# \- Production changes alone cannot prove equipment failure or identify the cause of downtime.

# \- Missing values, inconsistent dates and measurement units may affect the analysis.

# \- NPT performance cannot be reliably measured without verified downtime records and definitions.

# \- Findings will be limited to the available data and its quality.

# 

# \*\*First GitHub issue and next milestone:\*\*

# 

# First GitHub issue: Obtain and inspect the authentic Volve dataset, document its source and licence, and identify the available production and operational variables.

# 

# Next milestone: Complete the authentic data quality assessment, prepare the analysis dataset, calculate the selected KPIs and develop the first version of the Well Performance / NPT Dashboard.

