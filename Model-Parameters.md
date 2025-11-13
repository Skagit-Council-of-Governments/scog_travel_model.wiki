The SCOG Model has a significant number of model parameters, both within the model procedure sequence and saved externally.

## Within Visum Procedure Sequence

Many model parameters are included in the model procedure sequence and can be edited there directly. These include parameters for:

* Trip generation (internal person trips)
* Zone skimming and feedback using Method of Successive Averages (MSA)
* Trip distribution (internal and external auto trips)
* Time of Day and PA/AP directional factors for PA to OD conversion
* Auto Mode Share and Auto Occupancy factors
* VDF parameters for Assignment (private transport)

## Saved Outside Visum

### SharedData Folder

The SharedData folder contains all of the model parameters that are stored outside of Visum. Within this folder, several sub-folders correspond to a variety of modeling functions:

#### Filters

This folder contains Visum filters for various network objects. These are used during model runs to apply functions to a subset of zones, links, nodes, etc.

Filter | Description
-- | --
AllZones.fil | Zone No > 0
ExternalZones.fil | Zone No >= 1000
InternalZones.fil | Zone No < 1000
NodeVDF.fil | Node ControlType is 5, 20, or 43 (Stop control)
TSysCar.fil | TSysSet contains "C" (Cars are allowed)

#### HH_Submodel

##### Outputs

This folder contains CSV files that hold intermediate outputs of the household submodel before they are pasted into the Visum zone object table.

##### Parameters

This folder contains parameters for use in the household submodel, the script for which is described in the Scripts section below.

File | Description
-- | --
HHsize_income_2d_table.csv | Input table with household size - household income breakdown from census data (PUMS)
HHsize_vehicles_2d_table.csv | Input table with household size - household income breakdown from census data (PUMS)
HHsize_workers_2d_table.csv | Input table with household size x number of workers from census data (PUMS)
HHSizeModel.csv | Percentage of households of size (1, 2, 3, 4+) by average household size
IncomeModel.csv | Percentage of households of income (<25k, 25-50k, 50-75k, >75k) by average household income, indexed to regional income
NumberOfWorkersModel_MNL.csv | Model coefficients for classifying households by number of workers based on household size and income
NumberOfVehiclesModel_MNL.csv | Model coefficients for classifying households by number of vehicles based on household size, income, and number of workers

#### External

The External folder contains inputs for External model trips. The XX matrices in OMX format have been imported to Visum. The Replica XX trips are currently used in the model and resulted in better calibration to more recent counts, although the 2019 passive data is also available here.

File | Description
-- | --
Ext_Sta_Summary.csv | Contains external auto trip inputs used in the model for each external station
SCOG_Replica_XX_trips.omx | Base year XX matrix in OMX format, developed from Replica data 
SCOG_base_XX_trips.omx | Base year XX matrix in OMX format, developed from passive data collected in 2019 (not used in model)

#### Reports

The Reports folder contains :

File | Description
-- | --
Counts/calrepinfo.csv | List of queries for reporting model error by Area Type, Functional Class, AADT, and Screenlines
Counts/Auto_Counts.csv | Count data input including external station counts
Template/ | Contains CSV format templates for Reporting outputs

#### Scripts

The SCOG model uses several Python scripts to customize model processes that cannot be feasibly built through Visum functionality alone.

Script | Description
-- | --
Calc_Skim_Gap.py | Calculates the skim gap in the network to determine if the assignment feedback loop should be followed
Calrep.py | Calculates percent error, root mean squared error (RMSE), and other statistics for links with traffic counts
HH_SubModel.py | Breaks households out by size, income, and workers, with double and triple distributions as well
Prep_ExternalModel.py | Grows external trips (IX, XI, and XX) based on annual growth factors
TLFD.py | Calculates trip length frequency distributions for model calibration
VMTReport.py | Calculates model VMT by Functional Class
