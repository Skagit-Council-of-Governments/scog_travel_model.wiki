The SCOG Model produces model outputs within the Visum version file, and aggregated summaries stored in csv files and other formats.

# Within Visum Objects

Many model outputs are stored within their respective Visum network objects. These include:

* Zone household breakdowns by size, income, workers, and vehicles from the Household submodel
* Link flows, congested speeds and times, demand/capacity ratios
* Connector flows

# Saved Outside Visum

## Outputs Folder

During the Model_Runner.xml procedure sequence, the 'SCOG_Output_Processing.py' script is run. This script creates a timestamped folder named 'ModelRun_(DATE)-TIME' within the 'Outputs' folder to hold all model outputs from that run. This timestamped folder contains these subfolders:

#### Model Reporting

This folder contains csv files with summary statistics about different facets of the model. These include:

File | Description
-- | --
Matrix_Summary.csv | Contains the sum of all OD Demand matrices (no skims)
Model_Summary.csv | Overall summary of various model statistics
Total_Internal_Person_Trips_Summary.csv | Sum of internal person trips by purpose
Vehicle_Trips_Matrices_Summary.csv | Sum of vehicle trips by period
Vehicle_Trips_Summary.csv | Sum of vehicle trips by period, and internal vs. external

The following reports can be produced with additional setup of corridors:

File | Description
-- | --
Travel_Time_Corridor_Summary.csv | Free-flow vs. Congested travel time and level of service for corridors in the model region
Volume_Corridor_Summary.csv | Volumes and level of service for corridors in the model region

