[1.0 Model Overview [4](#model-overview)](#model-overview)

[1.1 3-Step Model Design [4](#step-model-design)](#step-model-design)

[1.2 Model History [5](#model-history)](#model-history)

[1.3 Model Enhancements [6](#model-enhancements)](#model-enhancements)

[Visum Scenario Management and data integration
[6](#visum-scenario-management-and-data-integration)](#visum-scenario-management-and-data-integration)

[Household Submodel [6](#household-submodel)](#household-submodel)

[Assignments for all Time Periods
[6](#assignments-for-all-time-periods)](#assignments-for-all-time-periods)

[Reporting [6](#reporting)](#reporting)

[2.0 Data [7](#data)](#data)

[2.1 Household Travel Survey
[7](#household-travel-survey)](#household-travel-survey)

[Survey re-processing for Income Imputation
[7](#survey-re-processing-for-income-imputation)](#survey-re-processing-for-income-imputation)

[2.2 Road network [7](#road-network)](#road-network)

[2.3 Zone System [8](#zone-system)](#zone-system)

[2.4 Road network [9](#road-network-1)](#road-network-1)

[2.5 Traffic Counts [12](#traffic-counts)](#traffic-counts)

[2.6 Passive OD Data (2019)
[13](#passive-od-data-2019)](#passive-od-data-2019)

[2.7 Replica [14](#replica)](#replica)

[2.8 Census Data [14](#census-data)](#census-data)

[2.9 Socioeconomic Data [14](#socioeconomic-data)](#socioeconomic-data)

[3.0 Household Submodels
[15](#household-submodels)](#household-submodels)

[3.1 Household Size [15](#household-size)](#household-size)

[3.2 Household Income [15](#household-income)](#household-income)

[3.3 Workers per Household
[16](#workers-per-household)](#workers-per-household)

[3.4 Vehicles Available per Household
[17](#vehicles-available-per-household)](#vehicles-available-per-household)

[3.5 Iterative Proportional Fitting
[18](#iterative-proportional-fitting)](#iterative-proportional-fitting)

[3.6 Household Submodel Validation
[18](#household-submodel-validation)](#household-submodel-validation)

[4.0 Model Parameters [20](#model-parameters)](#model-parameters)

[4.1 Trip Production Rates
[20](#trip-production-rates)](#trip-production-rates)

[4.2 Trip Attraction Rates
[21](#trip-attraction-rates)](#trip-attraction-rates)

[4.3 External Trip Model
[22](#external-trip-model)](#external-trip-model)

[4.4 Trip Distribution [23](#trip-distribution)](#trip-distribution)

[4.5 Time of Day and Directional Factors
[24](#time-of-day-and-directional-factors)](#time-of-day-and-directional-factors)

[4.6 Auto Mode Share and Occupancy
[24](#auto-mode-share-and-occupancy)](#auto-mode-share-and-occupancy)

[4.7 Assignment Parameters
[25](#assignment-parameters)](#assignment-parameters)

[Link Capacities [25](#link-capacities)](#link-capacities)

[Mid-Link Delay [26](#mid-link-delay)](#mid-link-delay)

[Intersection Delay [27](#intersection-delay)](#intersection-delay)

[Model Feedback [28](#model-feedback)](#model-feedback)

[5.0 Model Calibration [30](#model-calibration)](#model-calibration)

[5.1 Trip Generation Calibration
[30](#trip-generation-calibration)](#trip-generation-calibration)

[5.2 Trip Distribution Calibration
[30](#trip-distribution-calibration)](#trip-distribution-calibration)

[5.3 Network Adjustments
[39](#network-adjustments)](#network-adjustments)

[6.0 Model Validation [40](#model-validation)](#model-validation)

[6.1 Validation to FSUTMS Standards
[40](#validation-to-fsutms-standards)](#validation-to-fsutms-standards)

[6.2 Counts vs Volumes [42](#counts-vs-volumes)](#counts-vs-volumes)

[7.0 Future Year Forecasts
[43](#future-year-forecasts)](#future-year-forecasts)

[7.1 2045 and 2050 Socioeconomic Forecast
[43](#and-2050-socioeconomic-forecast)](#and-2050-socioeconomic-forecast)

[7.2 Planned Road Projects
[43](#planned-road-projects)](#planned-road-projects)

[8.0 Model Reports [45](#model-reports)](#model-reports)

[8.1 Model Summary [45](#model-summary)](#model-summary)

[8.2 Volume Corridors [45](#volume-corridors)](#volume-corridors)

[8.3 Travel Time Corridors
[46](#travel-time-corridors)](#travel-time-corridors)

**List of Figures**

[Figure 1: Zone System [9](#_Ref218601647)](#_Ref218601647)

[Figure 2: Model links by Functional Classification
[10](#_Ref218601979)](#_Ref218601979)

[Figure 3: Centroid Connectors near Anacortes
[11](#_Ref218602173)](#_Ref218602173)

[Figure 4: Centroid Connectors near Mount Vernon
[12](#_Ref218602290)](#_Ref218602290)

[Figure 5: Traffic Count Locations [13](#_Ref218602433)](#_Ref218602433)

[Figure 6: VISUM Junction Editor showing Turn Capacities and Delays
[28](#_Ref64468550)](#_Ref64468550)

[Figure 7: Screenlines and Traffic Count Locations
[38](#_Ref219460647)](#_Ref219460647)

[Figure 8: Daily Count vs Model Volume Scatterplot
[42](#_Ref218602986)](#_Ref218602986)

[Figure 9: Selected Corridors [46](#_Ref218602531)](#_Ref218602531)

**List of Tables**

[Table 2‑1: Regional Socioeconomic Data Summary
[14](#_Ref219451047)](#_Ref219451047)

[Table 3‑1: Number of Workers Model Parameters
[16](#_Toc220074364)](#_Toc220074364)

[Table 5‑1: HBW Calibrated Trip Rates
[20](#_Toc220074365)](#_Toc220074365)

[Table 5‑2: HBO Calibrated Trip Rates
[21](#_Toc220074366)](#_Toc220074366)

[Table 5‑3: NHB Calibrated Trip Rates
[21](#_Toc220074367)](#_Toc220074367)

[Table 4‑6: Current Model Effective Daily Trip Attractions
[22](#_Ref218677777)](#_Ref218677777)

[Table 4‑7: External Trip Generation Rates
[22](#_Ref219460339)](#_Ref219460339)

[Table 4‑8: Gravity Model Parameters
[23](#_Ref219461691)](#_Ref219461691)

[Table 4‑9: Time of Day and Directional Factors for Internal Trips
[24](#_Ref219366677)](#_Ref219366677)

[Table 4‑10: Time of Day and DIrectional Factors for External Trips
[24](#_Ref219461342)](#_Ref219461342)

[Table 4‑11: Auto Mode Share and Occupancy by Trip Purpose
[24](#_Toc220074373)](#_Toc220074373)

[Table 4‑12: External Trip Auto Occupancy Factors
[25](#_Ref219459672)](#_Ref219459672)

[Table 4‑13: Capacity and VDF Parameters by Link Type
[25](#_Ref219363602)](#_Ref219363602)

[Table 5‑4: Average Trip Lengths and COincidence Ratios
[37](#_Ref219460736)](#_Ref219460736)

[Table 5‑5: SCREENLINE RESULTS [39](#_Ref219459967)](#_Ref219459967)

[Table 6‑1: RMSE Validation by Volume Group
[40](#_Ref219451654)](#_Ref219451654)

[Table 6‑2: Percent Error Validation by Volume Group
[41](#_Ref219451641)](#_Ref219451641)

[Table 6‑3: Percent Error Validation by Functional Classification
[41](#_Ref219451643)](#_Ref219451643)

[Table 7‑1: List of Planned Road Projects
[43](#_Ref218603570)](#_Ref218603570)

[Table 8‑1: Travel Time Ratio Level of Service Thresholds
[46](#_Ref218692460)](#_Ref218692460)

# Model Overview

## 3-Step Model Design

The SCOG model uses an aggregate, trip-based, 3-step design that
generates trips at a zone level for cross-classified households,
distributes trips using a gravity model, and assigns trips to the road
network using a user equilibrium algorithm in PTV Visum 2024 software.
Pass-through travel patterns are provided by an exogenous input matrix
of external trips from Replica and adjusted to match base year traffic
counts. Trip Generation is influenced by a new household submodel, which
determines the distribution of households by size, income, number of
workers, and vehicle availability. While a 3-step model lacks a mode
choice model, regional person-trips are converted to auto vehicle trips
using auto mode share and occupancy factors developed from a recent
regional household travel survey.

```mermaid
graph TD;
    Preprocess
    HHSub[Household Submodel]
    PrepNet[Network Preprocessing]
    ExtGen["External Trip Generation (Vehicle Trips)"]
    ExtDist["External Trip Distribution (Vehicle Trips)"]
    TripGen["Trip Generation (Person Trips)"]
    InitSkim[Initial Skim]
    TripDist["Trip Distribution (Person Trips)"]
    VehTrips[Person to Auto Vehicle Trip Conversion]
    PA2OD[PA to OD and Time of Day Split]
    PMPkA[PM Peak Hour Assignment]
    MSASkim[MSA Skim]
    Preprocess-->HHSub
    Preprocess-->PrepNet
    Preprocess-->ExtGen-->ExtDist
    HHSub-->TripGen-->InitSkim-->TripDist-->VehTrips;
    ExtDist-->PA2OD;
    doFeedback{Converged?};
    VehTrips-->PA2OD-->PMPkA-->MSASkim-->doFeedback-.->|No| InitSkim;
    TODA[Time of Day Assignments]
    Daily[Sum Daily Link Volumes]
    doFeedback-->|Yes| TODA-->Daily-->Reports
```

## Model History

Previous versions of the model developed for 2012 and 2018 base years
used an Excel workbook for trip generation and production-attraction
balancing. RSG previously enhanced the model in the update to 2018 base
year by reviewing and correcting link types, number of lanes, and speed
limits in the network, including the assumed capacity of Interstate
links, which was lower than typical capacities found in other trip-based
models. Previously, there was some evidence of modified speed limits
being applied in the model to improve calibration. RSG has previously
and continues to recommend keeping actual speed limits in the network
and applying a uniform speed adjustment across links by functional class
and urban/rural area type and/or calibrating volume delay functions to
achieve typical free-flow and congested speeds, where speed data is
available.

## Model Enhancements

### Visum Scenario Management and data integration

This update overhauls the model and eliminates the need for an Excel
workbook to input household and employment data by zone and run trip
generation and balancing calculations. The household, population, and
employment inputs by zone are stored in Visum’s database as zone
attributes and used directly in the Trip Generation step via the model’s
procedure sequence. The result is a fully integrated Visum model which
also utilizes the Scenario Manager feature to enable users to run all
model scenarios with a single click. All model data inputs and
calculated model results are available in the Visum software.

### Household Submodel

This update adds a Household Submodel responsible for determining the
makeup of households by size, income, workers, and vehicles available in
each zone. Cross-classified households are then used in trip generation,
allowing for greater specificity in trip rates.

### Assignments for all Time Periods

The updated model generates all person trips at the daily level before
these trips are split and assigned by time period. This enhancement
allows for comparison of trips at the daily level and evaluation of
system performance in time periods beyond the PM Peak Hour.

### Reporting

The updated model also generates regional statistics and performance
reports for selected corridors as part of the model run.

# Data

## Household Travel Survey

A regional household travel survey is one of the best sources of data
for a regional travel demand model because these surveys obtain detailed
information about households and the trips they make on a typical day.
RSG conducted a household travel survey with 672 households and 1,343
people participated throughout Skagit County between October 5 and
December 2, 2021. This survey collected responses via web, telephone,
and via the rMove app, which uses detailed smartphone location and
movement data to improve trip recognition and data quality. Survey
responses collected with the assistance of GPS or smartphone location
typically result in higher reported household trip rates than older
recall surveys. 14,657 trips were reported across 4,130 complete
person-days and after processing results in an average trip rate of 8.16
trips per household, which is reasonable.[^1] While the survey was
delayed from 2020 to 2021 to limit the impact of the pandemic, COVID-19
business restrictions, work-from-home policies, and reduced survey
participation likely influenced the household travel survey.

### Survey re-processing for Income Imputation

While processing the survey to support this model development effort,
RSG found that 77 households refused to provide their household income,
corresponding to 27,306 weighted trips or 8% of total weighted trips.
RSG’s Travel Market Research team re-processed the survey using an
income imputation technique utilizing other household characteristics
and regional Census data to generally infer household income. This
imputed income was used in the trip rate estimation but ultimately
dropped from model trip generation for reasons discussed in section
[4.1](#trip-production-rates).

## Road network

The model road network was developed over previous modeling efforts in
PTV Visum software and reviewed by SCOG and RSG for accurate speeds,
functional class/link type, and number of traffic lanes.

<img src="./media/image4.png"
style="width:6.48472in;height:3.59407in" />

## Zone System

The model zone system is shown in [Figure 1](#_Ref218601647) with
internal zones in orange and external stations represented by circles in
blue. The zone system was developed by SCOG with review from RSG to
ensure that model zones nest within Census Tracts to improve
compatibility with Census data and to improve validation of the
household submodels at a tract level. The zones were also reviewed to
ensure that zone boundaries do not cross arterial links and the network
was reviewed to ensure that the level of network detail is supported by
zone size (smaller zones can support a more detailed network).

<figure>
<img src="./media/image5.png"
style="width:6.48472in;height:3.83611in" />
<figcaption><p><span id="_Ref218601647" class="anchor"></span>Figure 1:
Zone System</p></figcaption>
</figure>

## Road network

The model road network is shown in [Figure 2](#_Ref218601979) symbolized
by functional classification. The network was developed over previous
modeling efforts in PTV Visum software and reviewed by SCOG and RSG for
accurate speeds, functional class/link type, and number of traffic
lanes.

<figure>
<img src="./media/image4.png"
style="width:6.48472in;height:3.59407in" />
<figcaption><p><span id="_Ref218601979" class="anchor"></span>Figure 2:
Model links by Functional Classification</p></figcaption>
</figure>

The model zones are connected to the street network by centroid
connectors. The number of connectors per zone varies by zone size, and
presence of local roads and driveways. Large numbers of trips are
assigned to the network at specific loading points due to the aggregate
nature of the model. Centroid connectors should try to replicate where
traffic physically accesses the network, avoid creating shortcuts across
physical barriers, and the length of connectors should roughly align to
the average travel distance (and time) from points within the zone to
the nearby road network. [Figure 3](#_Ref218602173) shows the centroid
connectors near Anacortes where the network is particularly dense and
[Figure 4](#_Ref218602290) shows the centroid connectors near Mount
Vernon.

<figure>
<img src="./media/image6.png"
style="width:6.48472in;height:3.83611in" />
<figcaption><p><span id="_Ref218602173" class="anchor"></span>Figure 3:
Centroid Connectors near Anacortes</p></figcaption>
</figure>

<figure>
<img src="./media/image7.png"
style="width:6.48472in;height:3.83611in" />
<figcaption><p><span id="_Ref218602290" class="anchor"></span>Figure 4:
Centroid Connectors near Mount Vernon</p></figcaption>
</figure>

## Traffic Counts

Traffic count data was obtained from SCOG and WSDOT for 385 locations
along model links and spatially joined to network link identifiers. The
links with available count data are highlighted in red in [Figure
5](#_Ref218602433). The count data provides good coverage along state
routes and an enhanced density of counts in the urban centers of
Anacortes, Mount Vernon, Burlington, Sedro-Woolley.

<figure>
<img src="./media/image8.png" style="width:6.49236in;height:4.66389in"
alt="A map of a city AI-generated content may be incorrect." />
<figcaption><p><span id="_Ref218602433" class="anchor"></span>Figure 5:
Traffic Count Locations</p></figcaption>
</figure>

## Passive OD Data (2019)

Passive origin-destination (OD) data is a term for observations of
millions of individual trips that can be harnessed for travel modeling
and forecasting and simply understanding travel patterns in a region,
which can be collected using several different methods. RSG’s passive
data team assembled a dataset of Location-based Services (LBS) device
location data, collected by smartphone applications, for devices seen
inside the Skagit region between September 3 and October 3, 2019.[^2]
The raw time-stamped device locations were filtered to only include
high-quality devices and processed into an ordered trip list. These
trips are aggregated into a trip matrix by origin and destination
district. This data was provided to the team working on the model update
and was used to generate an OD matrix of external trips.

## Replica

[Replica](https://www.replicahq.com/) is a model-based tool utilizing
big data (including LBS) and retail datasets to synthesize passenger and
commercial vehicle trips and model traffic flows validated across large
multi-state regions. RSG used Replica’s Northwest model to obtain
external trip flows into, out of, and passing through the modeled area
of Skagit County as well as to generate comparison data for model
calibration including trip lengths by purpose.

## Census Data

The U.S. Census Bureau 2018-2022 5-year American Community Survey (ACS)
and Public Use Microdata Sample (PUMS) data were obtained to generate
inputs to the household submodels described in Chapter
[3.0](#household-submodels).

## Socioeconomic Data

The base year allocation and future year projections of population,
households, and employment by sector was performed by consultant CAI for
SCOG. After revising the zone system to better align with Census
boundaries, SCOG also revised these socioeconomic datasets. [Table
2‑1](#_Ref219451047) summarizes the model socioeconomic inputs for each
scenario year.

| Scenario      | Households | Population | Employment |
|---------------|-----------:|-----------:|-----------:|
| **2022 Base** |     49,919 |    128,635 |     59,572 |
| **2045**      |     63,004 |    158,268 |     80,096 |
| **2050**      |     65,162 |    163,664 |     85,076 |

<span id="_Ref219451047" class="anchor"></span>Table 2‑1: Regional
Socioeconomic Data Summary

# Household Submodels

The Household Submodels determine the makeup of households by zone from
a set of ACS and PUMS data including the total number of occupied
housing units, average and median income, and households by size, number
of workers, and number of vehicles available at the tract and block
group geographies. The Household Submodel outputs were validated against
the tract-level totals for these variables.

## Household Size

The Household Size model applies a stratification curve developed from
ACS data to determine the proportions of 1, 2, 3, and 4-plus person
households in each zone, based on the zone’s average household size in
the ACS.

## Household Income

The Household Income model uses a similar stratification curve method
using zonal income indexed to the regional average of \$103,550.
Households are categorized by income range, with Income 1 households
earning less than \$25,000, Income 2 between \$25,000 and \$50,000,
Income 3 between \$50,000 and \$75,000, and Income 4 greater than
\$75,000. For example, zones in a tract where the mean income is equal
to the regional average would have an index of 1 and based the
stratification curve 55% of the households would be categorized as
Income 4, 18% Income 3, 16% Income 2, and 11% Income 1.

## Workers per Household

The model determines the number of Workers per Household using a
multinomial logit (MNL) model. The model coefficients are fit to ACS
Public Use Microdata Sample (PUMS) individual household records. MNL
models determine the probability of selecting each alternative (0, 1, 2,
or 3+ workers) based on relative utility by additively applying the
listed coefficients to model data, including the outputs of prior steps.
The Alternative Specific Constant (ASC) is a parameter for each
alternative that can be used to calibrate the model to overall
alternative shares (if known) and zeros represent the base alternative,
typically the most common choice in the data.

| Parameter            | 0 Worker Base | 1 Worker | 2 Workers | 3+ Workers |
|----------------------|---------------|----------|-----------|------------|
| **ASC**              | 0             | 2.93     | 3.68      | 3.20       |
| **1-person HH**      | 0             | -2.39    | 0         | 0          |
| **2-person HH**      | 0             | -2.97    | -3.30     | 0          |
| **3-person HH**      | 0             | -1.59    | -1.85     | -1.85      |
| **4+-person HH**     | 0             | 0        | 0         | 0          |
| **INC1 (\< \$25k)**  | 0             | -1.84    | -3.97     | -9.02      |
| **INC2 (\$25-50k)**  | 0             | -0.736   | -2.01     | -3.99      |
| **INC3 (\$50-75k)**  | 0             | -0.15    | -0.761    | -1.59      |
| **INC4 (\>= \$75k)** | 0             | 0        | 0         | 0          |

<span id="_Toc220074364" class="anchor"></span>Table 3‑1: Number of
Workers Model Parameters

## Vehicles Available per Household

Vehicles Available per Household is also determined using a multinomial
logit (MNL) model.

<table style="width:100%;">
<colgroup>
<col style="width: 21%" />
<col style="width: 16%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr>
<th>Parameter</th>
<th>0 Vehicles</th>
<th>1 Vehicle</th>
<th><p>2 VehiCles</p>
<p>Base</p></th>
<th>3+ Vehicles</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ASC</strong></td>
<td>-3.73</td>
<td>-1.378</td>
<td>0</td>
<td>0.2</td>
</tr>
<tr>
<td><strong>1-person HH</strong></td>
<td>1.96</td>
<td>1.83</td>
<td>0</td>
<td>-0.187</td>
</tr>
<tr>
<td><strong>2-person HH</strong></td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><strong>3-person HH</strong></td>
<td>0</td>
<td>0.26</td>
<td>0</td>
<td>0.876</td>
</tr>
<tr>
<td><strong>4+-person HH</strong></td>
<td>0</td>
<td>-0.335</td>
<td>0</td>
<td>1.07</td>
</tr>
<tr>
<td><strong>INC1 (&lt; $25k)</strong></td>
<td>2.01</td>
<td>1.16</td>
<td>0</td>
<td>-0.834</td>
</tr>
<tr>
<td><strong>INC2 ($25-50k)</strong></td>
<td>0.929</td>
<td>1.06</td>
<td>0</td>
<td>-0.649</td>
</tr>
<tr>
<td><strong>INC3 ($50-75k)</strong></td>
<td>0</td>
<td>0.586</td>
<td>0</td>
<td>-0.582</td>
</tr>
<tr>
<td><strong>INC4 (&gt;= $75k)</strong></td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><strong>0-Worker HH</strong></td>
<td>-0.56</td>
<td>-0.563</td>
<td>0</td>
<td>-0.563</td>
</tr>
<tr>
<td><strong>1-Worker HH</strong></td>
<td>-0.56</td>
<td>-0.56</td>
<td>0</td>
<td>-0.563</td>
</tr>
<tr>
<td><strong>2-Worker HH</strong></td>
<td>-0.56</td>
<td>-0.56</td>
<td>0</td>
<td>-0.563</td>
</tr>
<tr>
<td><strong>3+-Worker HH</strong></td>
<td>-0.56</td>
<td>-0.56</td>
<td>0</td>
<td>-0.56</td>
</tr>
</tbody>
</table>

## Iterative Proportional Fitting

The set of models described each produce one-way distributions of the
various household characteristics. A final iterative proportional
fitting step is used to correct the joint distributions of household
characteristics (such as household size by income) by fitting the
results to joint distributions of household size by income, vehicles
available, and number of workers obtained from PUMS.

## Household Submodel Validation

The Household Submodels are validated to the ACS totals at the Census
Tract level. Percent RMSE refers to the relative root mean square error
and percent error refers to the percent difference from the target
value. RMSE values below 30% indicate good fit with the Census data.
Some individual choices within each model exceed this threshold, but
each model’s overall fit is within the threshold.

|                Group                |  % RMSE |    % Error |
|:-----------------------------------:|--------:|-----------:|
|         1-person Household          |     28% |     10.69% |
|         2-person Household          |     22% |     -3.39% |
|         3-person Household          |     43% |     -6.55% |
|       4-plus person Household       |     27% |      0.46% |
|     **Overall Household Size**      | **26%** |  **0.55%** |
| **Weighted Average Household Size** |  **4%** | **-1.55%** |
|          Income 1 (\< 25k)          |     37% |     -0.68% |
|          Income 2 (25-50k)          |     27% |     -0.88% |
|          Income 3 (50-75k)          |     27% |      2.13% |
|          Income 4 (\> 75k)          |     10% |      0.81% |
|         **Overall Income**          | **19%** |  **0.55%** |
|             Zero Worker             |     25% |    -10.43% |
|              1 Worker               |     25% |      5.80% |
|              2 Workers              |     23% |      1.62% |
|           3-plus Workers            |     59% |     -5.37% |
|         **Overall Workers**         | **28%** | **-1.78%** |
|            Zero Vehicles            |     88% |      2.43% |
|              1 Vehicle              |     23% |      2.52% |
|             2 Vehicles              |     21% |     -2.27% |
|           3-plus Vehicles           |     25% |     -7.74% |
|         **Overall Vehicle**         | **26%** | **-1.78%** |

# Model Parameters

## Trip Production Rates

RSG initially estimated trip rates directly from household travel survey
data. The Home-based Work rates estimated from the household survey are
largely similar to the calibrated rates. Adjustments were made to ensure
only households making work trips were included in the dataset.

The Home-based Other trip rate was initially estimated from household
survey data for cross-classified households by size and income. However,
there was a weak and illogical relationship between income and
trip-making behavior in the survey data. We would expect higher-income
households to make more trips than lower-income households. This
prompted a shift to cross-classified rates using household size and
vehicles available instead.

RSG initially estimated Non-Home-based trips separately on Work tours
and on Other tours to add more granularity to the non-Home-based trips
and provide a better linkage among work trips separately from non-work
trips. However, the relationship between income and trip-making also
affected the estimation of NHB-Other trips. Aggregating the
Non-Home-based trips into one dataset and a single NHB purpose yielded
rates that aligned with our expectations.

The final calibrated trip rates are applied per cross-classified
household. [Table 4‑1](#_Toc220074365) lists the daily Home-based Work
person trips per household by number of workers. [Table
4‑2](#_Toc220074366) lists the daily Home-based Other person trips per
household based on household size and number of vehicles available,
where the number of vehicles does not exceed the number of persons.
[Table 4‑3](#_Toc220074367) lists the daily Non-Home-based person trips
per household, also by household size and number of vehicles.

| Household Workers | Daily HBW Person Trips |
|-------------------|------------------------|
| Zero Workers      | 0                      |
| 1 Worker          | 0.64                   |
| 2 Workers         | 1.41                   |
| 3+ Workers        | 2.73                   |

<span id="_Toc220074365" class="anchor"></span>Table 4‑1: HBW Calibrated
Trip Rates

| HH Size       | Zero Vehicles | 1 Vehicle | 2 Vehicles | 3+ Vehicles |
|---------------|---------------|-----------|------------|-------------|
| **1 Person**  | 1.439         | 2.237     |            |             |
| **2 Person**  | 3.577         | 4.661     | 3.094      |             |
| **3 Person**  | 0.325         | 3.705     | 3.232      | 3.232       |
| **4+ Person** | 0.325         | 4.375     | 7.223      | 8.879       |

<span id="_Toc220074366" class="anchor"></span>Table 4‑2: HBO Calibrated
Trip Rates

| HH Size       | Zero Vehicles | 1 Vehicle | 2 Vehicles | 3+ Vehicles |
|---------------|---------------|-----------|------------|-------------|
| **1 Person**  | 3.560         | 2.204     |            |             |
| **2 Person**  | 1.608         | 2.105     | 2.765      |             |
| **3 Person**  | 0.316         | 3.993     | 3.551      | 3.551       |
| **4+ Person** | 0.316         | 2.494     | 4.201      | 5.132       |

<span id="_Toc220074367" class="anchor"></span>Table 4‑3: NHB Calibrated
Trip Rates

During calibration a factor of 0.9 was applied to trips produced in
rural zones outside of an urban growth area and a factor of 1.3 was
applied in urban zones to account for differences in travel behavior.

## Trip Attraction Rates

In prior versions of the model, SCOG used attraction rates by employment
category for the PM Peak hour based on ITE’s Trip Generation Report[^3]
for a PM Peak assignment. To update to a daily trip generation model,
RSG applied daily adjustment factors by trip purpose to scale these peak
hour rates up to a daily rate. The factors were developed by balancing
the attractions to the new model’s daily person trip productions. The
adjustment factors and resulting effective rates are shown in [Table
4‑4](#_Ref218677777).

| Employment Category | HBW Trips | HBO Trips | NHB Trips |
|:---|----|----|----|
| **Daily Adjustment Factor** | 8.44349 | 10.74088 | 7.62150 |
| **Retail trade, food services** | 1.0732 | 6.9461 | 4.6384 |
| **Finance, insurance, real estate, services** | 0.4500 | 2.1514 | 1.9610 |
| **Government** | 0.6299 | 1.7637 | 1.3063 |
| **Education** | 1.0487 | 4.7120 | 3.9449 |
| **Wholesale trade, transportation, utilities** | 0.6848 | 1.2255 | 1.0647 |
| **Manufacturing** | 0.3031 | 0.5070 | 1.1165 |
| **Agriculture, forestry, fishing, mining** | 0.3487 | 0.5113 | 0.6646 |
| **Health care, social assistance** | 0.7920 | 3.3533 | 2.1493 |

<span id="_Ref218677777" class="anchor"></span>Table 4‑4: Current Model
Effective Daily Trip Attractions

## External Trip Model

External trips are generated as vehicle trips matching traffic counts at
the external stations using Replica data to derive the share of trips by
purpose. The internal ends of IX and XI trips are generated using trip
rates borrowed from the SRTC model developed for Spokane. [Table
4‑5](#_Ref219460339) describes the production and attraction
calculations for internal-external travel.

<table>
<caption><p><span id="_Ref219460339" class="anchor"></span>Table 4‑5:
External Trip Generation Rates</p></caption>
<colgroup>
<col style="width: 21%" />
<col style="width: 20%" />
<col style="width: 28%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr>
<th>Purpose</th>
<th>Production is</th>
<th>Production</th>
<th>Attraction</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>XI Work</strong></td>
<td>External end</td>
<td>XI Work portion of external traffic count</td>
<td>Employment * 0.433</td>
</tr>
<tr>
<td><strong>IX Work</strong></td>
<td>Internal end</td>
<td>HBW Productions * 0.07</td>
<td>IX Work portion of external traffic count</td>
</tr>
<tr>
<td><strong>XI/IX Non-Work</strong></td>
<td>External end</td>
<td>XI/IX Non-Work portion of external traffic count</td>
<td><p>Retail Employment * 0.573</p>
<p>Office Employment * 0.06</p>
<p>Households * 0.04</p></td>
</tr>
</tbody>
</table>

## Trip Distribution

Distribution of trips in the SCOG model is accomplished by applying
Gravity models through Visum’s Trip Distribution procedure. Visum’s
“combined” gravity model implementation produces the friction between
zones as a function of utility (U), in this case the travel time between
zones.

``` math
f(U) = U^{b}e^{(cU)}
```

The b and c parameters are listed in [Table 4‑6](#_Ref219461691).
Internal trip parameters were estimated from the household travel survey
while external trip parameters were estimated from Replica data. Model
trip lengths are compared to survey and Replica data in section
[5.2](#trip-distribution-calibration).

| Trip Purpose       | B Parameter | C Parameter |
|--------------------|------------:|------------:|
| **HBW**            |      -1.096 |           0 |
| **HBO**            |        -1.2 |     -0.0572 |
| **NHB**            |     -0.0284 |      -0.235 |
| **IX Work**        |        -2.5 |        0.05 |
| **XI Work**        |        -3.8 |        0.09 |
| **XI/IX Non-Work** |        -3.8 |       0.112 |

<span id="_Ref219461691" class="anchor"></span>Table 4‑6: Gravity Model
Parameters

## Time of Day and Directional Factors

The temporal distribution and direction (leaving vs. arriving at home)
of trips observed in the household travel survey was used to develop
factors to split trips into time of day periods and by direction. The
daily trips are split into each time period and by direction using the
shares in [Table 4‑7](#_Ref219366677). For example, 21% of daily
Home-based Work trips leave home in the AM period and 28% arrive home in
the OP period. Non-Home-based trips are equally split by direction.
[Table 4‑8](#_Ref219461342) lists the same factors for the
internal-external trip purposes.

<table style="width:95%;">
<caption><p><span id="_Ref219366677" class="anchor"></span>Table 4‑7:
Time of Day and Directional Factors for Internal Trips</p></caption>
<colgroup>
<col style="width: 13%" />
<col style="width: 19%" />
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"></th>
<th style="text-align: center;">Period</th>
<th colspan="2" style="text-align: center;">HBW</th>
<th colspan="2" style="text-align: center;">HBO</th>
<th colspan="2" style="text-align: center;">NHB</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
</tr>
<tr>
<td style="text-align: center;"><strong>AM</strong></td>
<td style="text-align: center;">7-9 am</td>
<td style="text-align: center;">21.32%</td>
<td style="text-align: center;">0.04%</td>
<td style="text-align: center;">9.20%</td>
<td style="text-align: center;">2.40%</td>
<td style="text-align: center;">4.04%</td>
<td style="text-align: center;">4.04%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>PM</strong></td>
<td style="text-align: center;">2-5 pm</td>
<td style="text-align: center;">3.29%</td>
<td style="text-align: center;">15.58%</td>
<td style="text-align: center;">9.21%</td>
<td style="text-align: center;">14.84%</td>
<td style="text-align: center;">13.66%</td>
<td style="text-align: center;">13.66%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>OP</strong></td>
<td style="text-align: center;"><p>Midnight to 7 am,</p>
<p>9 am to 2 pm,</p>
<p>5 pm to Midnight</p></td>
<td style="text-align: center;">31.65%</td>
<td style="text-align: center;">28.12%</td>
<td style="text-align: center;">29.29%</td>
<td style="text-align: center;">35.07%</td>
<td style="text-align: center;">32.30%</td>
<td style="text-align: center;">32.30%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>PM Peak</strong></td>
<td style="text-align: center;">Average PM hour</td>
<td style="text-align: center;">1.41%</td>
<td style="text-align: center;">4.75%</td>
<td style="text-align: center;">2.99%</td>
<td style="text-align: center;">4.43%</td>
<td style="text-align: center;">5.71%</td>
<td style="text-align: center;">5.71%</td>
</tr>
</tbody>
</table>

<table style="width:95%;">
<caption><p><span id="_Ref219461342" class="anchor"></span>Table 4‑8:
Time of Day and DIrectional Factors for External Trips</p></caption>
<colgroup>
<col style="width: 13%" />
<col style="width: 19%" />
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"></th>
<th style="text-align: center;">Period</th>
<th colspan="2" style="text-align: center;">IX Work</th>
<th colspan="2" style="text-align: center;">XI Work</th>
<th colspan="2" style="text-align: center;">XI/IX Non-work</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
<td style="text-align: center;"><strong>PA</strong></td>
<td style="text-align: center;"><strong>AP</strong></td>
</tr>
<tr>
<td style="text-align: center;"><strong>AM</strong></td>
<td style="text-align: center;">7-9 am</td>
<td style="text-align: center;">10.88%</td>
<td style="text-align: center;">0.25%</td>
<td style="text-align: center;">10.97%</td>
<td style="text-align: center;">0.16%</td>
<td style="text-align: center;">6.11%</td>
<td style="text-align: center;">5.02%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>PM</strong></td>
<td style="text-align: center;">2-5 pm</td>
<td style="text-align: center;">4.00%</td>
<td style="text-align: center;">20.18%</td>
<td style="text-align: center;">3.12%</td>
<td style="text-align: center;">21.06%</td>
<td style="text-align: center;">11.79%</td>
<td style="text-align: center;">12.39%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>OP</strong></td>
<td style="text-align: center;"><p>Midnight to 7 am,</p>
<p>9 am to 2 pm,</p>
<p>5 pm to Midnight</p></td>
<td style="text-align: center;">29.43%</td>
<td style="text-align: center;">35.25%</td>
<td style="text-align: center;">29.88%</td>
<td style="text-align: center;">34.80%</td>
<td style="text-align: center;">32.21%</td>
<td style="text-align: center;">32.47%</td>
</tr>
<tr>
<td style="text-align: center;"><strong>PM Peak</strong></td>
<td style="text-align: center;">Average PM hour</td>
<td style="text-align: center;">1.03%</td>
<td style="text-align: center;">7.12%</td>
<td style="text-align: center;">0.88%</td>
<td style="text-align: center;">7.27%</td>
<td style="text-align: center;">4.07%</td>
<td style="text-align: center;">4.08%</td>
</tr>
</tbody>
</table>

## Auto Mode Share and Occupancy

Auto mode share and occupancy factors were calculated from the *2021
Skagit Travel Survey*[^4] for each trip purpose to convert person trips
to vehicle trips. Occupancy is the average number of occupants per
vehicle trip, calculated as the total number of person trips divided by
total vehicle trips. External trips are generated as vehicle trips and
do not use these factors.

| Trip Purpose | Survey Auto Mode Share | Survey Auto Occupancy |
|--------------|-----------------------:|----------------------:|
| HBW          |                 0.9652 |                1.0310 |
| HBO          |                 0.8705 |                1.4900 |
| NHB          |                 0.8927 |                1.2259 |

<span id="_Toc220074373" class="anchor"></span>Table 4‑9: Auto Mode
Share and Occupancy by Trip Purpose

For external trips, auto occupancies were developed from Replica data to
report total model person trips in the model summary. The external
vehicle trips are multiplied by the auto occupancies in [Table
4‑10](#_Ref219459672) to derive person trips. These rates were developed
from a combination of household travel survey and Replica data.

| sPurpose           | Auto Occupancy |
|--------------------|----------------|
| **IX and XI Work** | 1.03           |
| **IX/XI Non-Work** | 1.5            |
| **XX**             | 1.8            |

<span id="_Ref219459672" class="anchor"></span>Table 4‑10: External Trip
Auto Occupancy Factors

## Assignment Parameters

The final step in a trip-based model is to assign the demand to the
model network to estimate network traffic flows and network travel
conditions such as travel time. Network assignment is a mathematical
problem expressed as a travel cost optimization problem for each OD pair
on a model network. Most assignment algorithms are based on Wardrop's
first principle which simply states that at equilibrium not a single
driver may change paths without incurring a greater travel impedance.

### Link Capacities

The 2018 model carried forward 30 link types with variations for
functional class and capacity in vehicles per lane, per hour. Each link
type is associated with a specific Volume Delay Function (VDF) that is
used to calculate congested mid-link travel time and delay given
assigned demand over link capacity. The Link Types are grouped by
functional class, capacity, and VDF parameters in [Table
4‑11](#_Ref219363602). The A and C parameters are inputs to the volume
delay function described below.

<table style="width:100%;">
<caption><p><span id="_Ref219363602" class="anchor"></span>Table 4‑11:
Capacity and VDF Parameters by Link Type</p></caption>
<colgroup>
<col style="width: 18%" />
<col style="width: 24%" />
<col style="width: 17%" />
<col style="width: 19%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr>
<th>Link Type Numbers</th>
<th>Typical Functional CLasses</th>
<th><p>Capacity</p>
<p>Vehicles per Hour Per Lane</p></th>
<th>a parameter</th>
<th>C parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td>2-8</td>
<td>Interstate</td>
<td>2200</td>
<td>10</td>
<td>1.01</td>
</tr>
<tr>
<td>11-19</td>
<td>Ramps</td>
<td>1200-1500</td>
<td>10</td>
<td>1.01</td>
</tr>
<tr>
<td>20-29</td>
<td>State Highway Freeways and Arterials</td>
<td>1600</td>
<td>10</td>
<td>1.01</td>
</tr>
<tr>
<td>30-49</td>
<td>Rural Arterials</td>
<td>900-1600</td>
<td>8</td>
<td>0.91</td>
</tr>
<tr>
<td>50-69</td>
<td>Rural Collectors and Arterials</td>
<td>900-1100</td>
<td>6</td>
<td>0.89</td>
</tr>
<tr>
<td>70-79</td>
<td>Urban Arterials</td>
<td>850-1250</td>
<td>4</td>
<td>0.86</td>
</tr>
<tr>
<td>80-89</td>
<td>Urban Collectors and Local Roads</td>
<td>650-800</td>
<td>4</td>
<td>0.86</td>
</tr>
<tr>
<td>92</td>
<td>Local Roads</td>
<td>500</td>
<td>4</td>
<td>0.86</td>
</tr>
</tbody>
</table>

### Mid-Link Delay

The VDFs specified in the model procedure parameters are Conical
functions that result in increasing delays when assigned demand
approaches link capacity. The Conical function is presented in [Equation
1](#_Ref219362261). As with all static user equilibrium assignment
models, assigned demand may exceed link capacity, resulting in
increasingly excessive delay on heavily traveled links. The feedback
mechanism allows for trip distribution to react to these delays
potentially shifting trips to alternate destinations with shorter
congested travel times.

<span id="_Ref219362261" class="anchor"></span>Equation 1: Conical
Volume Delay Function

``` math
{t_{cur} = t_{0}\left( 2 + \sqrt{a^{2} \times (1 - sat)^{2} + b^{2}} - a \times (1 - sat) - b \right)
}{b = \frac{2a - 1}{2a - 2}
}{sat = \ \frac{q}{q_{\max} \times c}}
```

Where:

$`t_{cur}`$ is the congested travel time

$`t_{0}`$ is the free-flow travel time

$`a,\ b,c`$ are user-supplied parameters

$`q`$ is assigned demand on the link

$`q_{\max}`$ is the link capacity

### Intersection Delay

VISUM networks can use 3 methods for calculating delay at intersections:
node capacity, turn delays, or intersection capacity analysis (ICA).
Node capacity is the simplest, evaluating all turning movements using a
total node capacity for one VDF. Turn delays are calculated based on
separate VDFs and capacity for each turning movement. ICA is based on
the Highway Capacity Manual (HCM) which specifies guidelines on
calculating the level of service using detailed junction geometry and
various control strategies. Since ICA is more complex, it is typically
not used.

In most cases, the 2012 model uses turn delays. At nodes where turns are
permitted, the procedure sequence sets capacity for each turn from the
defined capacity in Turn Standards, based on adjacent link capacity and
major flows. Typically, through traffic on the higher volume or higher
functional class road is set as the major flow for a given node, but
this can be altered manually. VISUM selects from a set of volume-delay
functions defined in Turn Standards based on the turning movement.
[Figure 6](#_Ref64468550) shows the turn-specific capacity (CapPrT),
free-flow time (t0PrT), and congested time (TCur) in VISUM’s Junction
Editor. Node capacity for all nodes is set to 9999 in the procedure
sequence and is effectively ignored.

<figure>
<img src="./media/image9.png" style="width:4.77379in;height:4.14065in"
alt="A screenshot of a computer AI-generated content may be incorrect." />
<figcaption><p><span id="_Ref64468550" class="anchor"></span>Figure 6:
VISUM Junction Editor showing Turn Capacities and
Delays</p></figcaption>
</figure>

#### Two-way Stop Control

Intersection nodes with two-way stop traffic control use node capacity.
For these nodes, the capacity defined in Turn Standards is 9999 and
effectively ignored. The procedure sequence selects two-way stop nodes
and sets the node capacity to 2x the highest capacity of the adjacent
links. According to the 2012 model documentation, this delay should only
be applied to the intersection approaches with stop signs, which should
have the “TModel delay link for turns” set to 1. Other approaches should
have this attribute set to 0.

### Model Feedback

Travel models generally work sequentially wherein the person demand is
generated first and then assigned to the network. However, the generated
congestion is also an input to the demand model. In most travel models,
this problem is solved by iterating the model. At each iteration, the
congested travel times from the previous assignment is ‘fed back’ to
demand generation and distribution. This process is repeated until
convergence is achieved. It is insufficient to simply feedback the
congested skims since the model system may oscillate between iterations
and never converge. Therefore, the travel time skims are averaged
between each iteration. RSG carried forward the feedback mechanism used
in the 2018 base year SCOG model using the Method of Successive Averages
(MSA) to update the skims used for trip distribution in each iteration.
The MSA method averages the congested PM Peak skims from the previous
iteration and current iteration to feedback into the next iteration. The
congested time skims are averaged as follows:

$`T_{feedback,n} = 0.4*T_{feedback,\ \ n - 1} + 0.6*T_{Cur,n}`$

# Model Calibration

## Trip Generation Calibration

Trip Generation rates were estimated from survey data and adjusted as
described in section [4.1](#trip-production-rates) above. During
calibration a factor of 0.9 was applied to trips produced in rural zones
outside of an urban growth area and a factor of 1.3 was applied in urban
zones to account for differences in travel behavior.

## Trip Distribution Calibration

Trip Distribution calibration involved evaluating the model’s
performance using the initially estimated gravity model parameters and
adjusting based on overall average trip lengths, trip length frequency
distributions, and screenline analysis.

Trip length frequency distributions (TLFD) provide insight to the
distribution of travel times and distances and model trip lengths can be
validated against survey and Replica data. Screenline analysis validates
the trip distribution or destination choice aspect of the travel model
by comparing model volumes to traffic counts along defined screenlines
that preferably bisect the model such that all travel across the
screenline is captured in the analysis.

#### Trip Length Frequency Distributions

TLFDs for each trip purpose in the model, household travel survey, and
Replica data are shown below. Each graph shows the portion of trips by
trip length in miles. [Table 5‑1](#_Ref219460736) presents the model
average trip length compared to trip lengths from the survey data and
obtained from Replica. Coincidence ratio refers to the overlap of TLFD
curves, with 0.8 or 80% overlap considered well calibrated. Because only
Skagit residents are included in the survey, this dataset is not
applicable to the XI Work purpose representing non-residents commuting
into Skagit County from outside the region. Similarly, survey IX/XI
Non-Work and XX trips do not capture all markets traveling through
Skagit County. Replica data was obtained to improve our understanding of
these purposes.

<table>
<caption><p><span id="_Ref219460736" class="anchor"></span>Table 5‑1:
Average Trip Lengths and COincidence Ratios</p></caption>
<colgroup>
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 15%" />
<col style="width: 17%" />
<col style="width: 15%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr>
<th>Trip Purpose</th>
<th style="text-align: right;">Model Trip Length (miles)</th>
<th style="text-align: right;">Survey Trip Length (miles)</th>
<th style="text-align: right;">Model vs. Survey Coincidence Ratio</th>
<th style="text-align: right;">Replica Trip Length (miles)</th>
<th style="text-align: right;">Model vs. Replica Coincidence Ratio</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>HBW</strong></td>
<td style="text-align: right;">8.87</td>
<td style="text-align: right;">8.89</td>
<td style="text-align: right;">0.628</td>
<td style="text-align: right;">7.15</td>
<td style="text-align: right;">0.799</td>
</tr>
<tr>
<td><strong>HBO</strong></td>
<td style="text-align: right;">5.85</td>
<td style="text-align: right;">5.41</td>
<td style="text-align: right;">0.806</td>
<td style="text-align: right;">5.99</td>
<td style="text-align: right;">0.797</td>
</tr>
<tr>
<td><strong>NHB</strong></td>
<td style="text-align: right;">4.39</td>
<td style="text-align: right;">3.95</td>
<td style="text-align: right;">0.638</td>
<td style="text-align: right;">5.03</td>
<td style="text-align: right;">0.794</td>
</tr>
<tr>
<td><strong>IX Work</strong> (Residents)</td>
<td style="text-align: right;">15.34</td>
<td style="text-align: right;">15.26</td>
<td style="text-align: right;">0.368</td>
<td style="text-align: right;">15.75</td>
<td style="text-align: right;">0.711</td>
</tr>
<tr>
<td><p><strong>XI Work</strong></p>
<p>(Non-Residents)</p></td>
<td style="text-align: right;">14.91</td>
<td style="text-align: right;">NA</td>
<td style="text-align: right;">NA</td>
<td style="text-align: right;">17.47</td>
<td style="text-align: right;">0.666</td>
</tr>
<tr>
<td><strong>IX/XI Non-Work</strong></td>
<td style="text-align: right;">16.00</td>
<td style="text-align: right;">15.18</td>
<td style="text-align: right;">0.502</td>
<td style="text-align: right;">15.69</td>
<td style="text-align: right;">0.746</td>
</tr>
<tr>
<td><strong>External-External (XX)</strong></td>
<td style="text-align: right;">30.41</td>
<td style="text-align: right;">23.84</td>
<td style="text-align: right;">0.083</td>
<td style="text-align: right;">15.69</td>
<td style="text-align: right;">0.505</td>
</tr>
</tbody>
</table>

#### Screenlines

Screenlines from the 2018 model were retained for 2022 model validation
while additional screenlines were used for calibration purposes. [Figure
7](#_Ref219460647) shows all screenlines evaluated in the model.

<figure>
<img src="./media/image10.png"
style="width:6.48472in;height:3.69514in" />
<figcaption><p><span id="_Ref219460647" class="anchor"></span>Figure 7:
Screenlines and Traffic Count Locations</p></figcaption>
</figure>

[Table 5‑2](#_Ref219459967) compares the volume against the observed
counts for 8 of the screenlines where there are at least 3 traffic count
locations along the screenline. Count coverage is critical to evaluating
screenlines as uncounted links effectively bypass the screenline. New
screenlines were created to ensure that screenlines iteratively improved
through calibration, however RSG ultimately relied on the trip lengths
and TLFD coincidence ratios to validate trip distribution.

| Screenline                  | \# Counts | % Error | % RMSE |
|:----------------------------|----------:|--------:|-------:|
| **8 EW Northwest County**   |         3 |    7.48 |  14.84 |
| **9 NS Mount Vernon**       |         4 |  -24.71 |  44.71 |
| **10 EW Mount Vernon**      |         4 |   22.09 |  32.50 |
| **12 EW Fidalgo Bay**       |         2 |   18.85 |  28.34 |
| **13 Sedro-Woolley Cordon** |         7 |    3.83 |  40.26 |
| **14 NS Bow Hill Rd**       |         4 |  -27.15 |  58.27 |
| **15 Anacortes**            |         7 |    3.08 |  26.41 |
| **16 Outer Mount Vernon**   |         5 |  -21.62 |  51.28 |

<span id="_Ref219459967" class="anchor"></span>Table 5‑2: SCREENLINE
RESULTS

## Network Adjustments

In some cases, centroid connectors were moved and model links
representing local streets were closed to traffic in Visum to balance
network detail with zone detail and improve calibration. SCOG staff also
reviewed the model network and made adjustments to ensure link
attributes such as speed limit, number of lanes, and functional
classification matched real-world conditions.

# Model Validation

## Validation to FSUTMS Standards

RSG adopted the Florida DOT Florida State Urban Transportation Model
System (FSUTMS) validation guidelines[^5] to assist in the determination
of a properly validated model. The FSUTMS guidelines have two levels of
maximum acceptable error: “acceptable” and “preferred.”

The difference between modeled flows and base year traffic counts is the
model error. Error statistics are calculated as a percentage of the
traffic count, called percent error, and in terms of root mean square
error (RMSE). Percent RMSE is the RMSE divided by the average observed
count value and expressed as a percent.

[Table 6‑1](#_Ref219451654) list the model RMSE versus FSUTMS acceptable
and preferable thresholds by volume group. The model falls within the
acceptable thresholds in all cases. [Table 6‑2](#_Ref219451641) lists
the model percent error versus FSUTMS acceptable and preferable
thresholds by volume group. The model falls within the preferable
thresholds in all cases. [Table 6‑3](#_Ref219451643) lists the model
percent error versus FSUTMS acceptable and preferable thresholds by
functional classification. The model is within the preferable thresholds
for all functional classes.

| Volume Range    | Model RMSE | Acceptable | Preferable |
|-----------------|-----------:|-----------:|-----------:|
| AADT \< 5k      |      61.30 |        100 |         45 |
| AADT 5k to 10k  |      37.74 |         45 |         35 |
| AADT 10k to 15k |      31.34 |         35 |         27 |
| AADT 15k to 20k |      21.97 |         30 |         25 |
| AADT 20k to 30k |      16.15 |         27 |         15 |
| AADT 30k to 50k |      11.57 |         25 |         15 |
| AADT 50k to 60k |  *No Data* |         20 |         10 |
| AADT \> 60k     |  *No Data* |         19 |         10 |
| Areawide        |      43.75 |         45 |         35 |

<span id="_Ref219451654" class="anchor"></span>Table 6‑1: RMSE
Validation by Volume Group

| Volume Range    | Model Percent Error | Acceptable | Preferable |
|-----------------|--------------------:|-----------:|-----------:|
| AADT \< 10k     |               -2.98 |     +/- 50 |     +/- 25 |
| AADT 10k to 30k |               -0.14 |     +/- 30 |     +/- 20 |
| AADT 30k to 50k |                7.29 |     +/- 25 |     +/- 15 |
| AADT 50k to 65k |           *No Data* |     +/- 20 |     +/- 10 |
| AADT 65k to 75k |           *No Data* |     +/- 15 |      +/- 5 |
| AADT \> 75k     |           *No Data* |     +/- 10 |      +/- 5 |
| Areawide        |               -1.18 |      +/- 5 |      +/- 2 |

<span id="_Ref219451641" class="anchor"></span>Table 6‑2: Percent Error
Validation by Volume Group

| Functional Class | Model Percent Error | Acceptable | Preferable |
|------------------|--------------------:|-----------:|-----------:|
| Freeway          |                3.97 |      +/- 7 |      +/- 6 |
| Arterials        |               -7.94 |     +/- 15 |     +/- 10 |
| Collectors       |                0.14 |     +/- 25 |     +/- 20 |

<span id="_Ref219451643" class="anchor"></span>Table 6‑3: Percent Error
Validation by Functional Classification

## Counts vs Volumes

The scatter plot in [Figure 8](#_Ref218602986) visually displays the
individual link-level differences between model predicted volumes and
observed traffic counts, where accurately predicted base year volumes
are clustered around a diagonal line of y=x (in orange). The dotted line
fitted to the data shows that the model tends to slightly over-predict
link volumes and the R-squared (goodness of fit) value of 0.87 shows
that the model is well fitted to the base year traffic counts overall.
The scatter plot was used in calibration to identify and investigate
poorly performing outlier links.

<figure>
<img src="./media/image11.png"
style="width:5.50694in;height:3.71389in" />
<figcaption><p><span id="_Ref218602986" class="anchor"></span>Figure 8:
Daily Count vs Model Volume Scatterplot</p></figcaption>
</figure>

# Future Year Forecasts

## 2045 and 2050 Socioeconomic Forecast

## Planned Road Projects

Future year road projects were created using Visum’s Scenario Management
feature, where each road project is created as a separate modification.
The projects listed in [Table 7‑1](#_Ref218603570) were selected from
the full set of regionally significant transportation projects where
applicable to the model. Modeled projects typically include new or
removed road segments, added or removed traffic lanes, and changes to
functional classification and speed limit.

| Modification Number | Code | Project Description |
|:---|----|:---|
| 5 | ANA-1 | 12th & K Ave Roundabout |
| 6 | ANA-2 | Add right turn lane at SR20 and Thompson Rd |
| 7 | BUR-1 | Construct new frontage road between George Hopper and Cascade Mall Dr |
| 8 | BUR-2 | Construct grade separated RR crossing and extend Gilkey between Spruce and Anacortes |
| 9 | BUR-3 | Extend Spruce to Pease Rd |
| 10 | BUR-4 | Construct roundabout at Burlington Blvd and Fairhaven |
| 11 | CON-1 | Construct school secondary access road |
| 12 | SW-1 | Jones/John Liner RR undercrossing (Reed to Sapp) |
| 13 | MV-1 | Riverside Drive/Pacific Place Intersection Improvements (oblong roundabout) |
| 14 | MV-2 | Blackburn Rd Extension - New "Complete Street" between little Mountain Rd and Eaglemont |
| 15 | MV-3 | Hickox Rd/I-5 Interchange Improvements - complete N side of freeway interchange to provide full access |
| 16 | MV-4 | Kincaid Street Complete Streets Improvements - add roundabouts |
| 17 | MV-5 | 30th Street Extension - New roadway extension connecting Blackburn with 27th. Will also reconfigure intersection of Blackburn and Little Mountain |
| 18 | SC-1 | MARINE DRIVE / ROSARIO ROAD / MARINE WYE DRIVE INTERSECTION IMPROVEMENTS - roundabouts |
| 19 | SC-2 | COOK ROAD / I-5 INTERCHANGE VICINITY IMPROVEMENTS Add R turn lane to NB off ramp. Add EB travel lane |
| 20 | SAM-1 | SR 20 - Campbell Lake Road - Intersection Improvements - add roundabout |
| 21 | WSDOT-1 | I-5 Speed Limit Change - Increased to 70 btwn Chuckanut and Cook Rd exits |
| 24 | SW-2 | Trail Road Improvements Phase 1 - construct new arterial and shared use path |
| 25 | SC-3 | Make intersection improvements on Old Hwy 99 with Bow Hill Road/Prairie Road - roundabout |
| 26 | 2050NB-Additions | Network edits that should be included in the 2050 Baseline. All built between 2022 and 2026 |
| 27 | WSDOT-2 | SR20/Burlington to Sedro-Woolley Corridor Improvements. Roundabouts at Gardner, District Line and Collins |

<span id="_Ref218603570" class="anchor"></span>Table 7‑1: List of
Planned Road Projects

# Model Reports

The updated model automatically produces summary reports for various
regional and link-level statistics at the end of each model run.

## Model Summary

The Model Summary reports Vehicle Miles Traveled (VMT), Vehicle Hours
Traveled (VHT), and Vehicle Hours of Delay (VHD) at a regional level on
a daily and time period basis. This report also includes totals for
scenario inputs (population, employment, and households), number of
person and vehicle trips, and ratios of VMT, VHT, and VHD per capita and
per household.

## Volume Corridors

The Volume Corridor Summary applies the Florida DOT Quality/Level of
Service[^6] method to calculate average volumes and Level of Service
(LOS) along each selected corridor shown in [Figure 9](#_Ref218602531).
This method compares adjusted model volumes to maximum service volumes
in the Generalized Service Volume Tables and returns the associated LOS
grade on an A to F scale for the Daily and PM Peak volumes.

<figure>
<img src="./media/image12.png"
style="width:6.48472in;height:3.69514in" />
<figcaption><p><span id="_Ref218602531" class="anchor"></span>Figure 9:
Selected Corridors</p></figcaption>
</figure>

## Travel Time Corridors

The Travel Time Corridor Summary reports the ratio of congested to
theoretical free-flow travel time for the same set of corridors as the
Volume Corridor Summary and reports the corresponding level of service
based on the thresholds shown in [Table 8‑1](#_Ref218692460).

| Congested / Free-flow Travel time Ratio | Level of Service |
|-----------------------------------------|------------------|
| \<=1.17                                 | A                |
| \>1.17-1.50                             | B                |
| \>1.50-2.00                             | C                |
| \>2.00-2.50                             | D                |
| \>2.50-3.32                             | E                |
| \>=3.33                                 | F                |

<span id="_Ref218692460" class="anchor"></span>Table 8‑1: Travel Time
Ratio Level of Service Thresholds

[^1]: Typical MPO model household trip rates range from 7.0 to 11.5
    trips per household according to *NCHRP Report 716 Travel Demand
    Forecasting: Parameters and Techniques* (2012).

[^2]: Add reference to 2019 passive data processing report by RSG

[^3]: ITE Trip Generation,
    <https://www.ite.org/technical-resources/topics/trip-and-parking-generation/>

[^4]: RSG, prepared for Skagit Council of Governments. 2021 Skagit
    Travel Survey: Final Report. June 2022.

[^5]: Florida Department of Transportation and Cambridge Systematics.
    *FSUTMS-Cube Framework Phase II--Model Calibration and Validation
    Standards—Final Report*. 2008.

[^6]: Florida Department of Transportation. 2023 Multimodal
    Quality/Level of Service Handbook. January 2023.
    <https://fdotwww.blob.core.windows.net/sitefinity/docs/default-source/planning/systems/systems-management/document-repository/qlos/fdot_qlos_handbook_v6-0_clean_aug-2025_complete-streets-replaced-with-context-based-solutions.pdf?sfvrsn=8c661dac_1>
