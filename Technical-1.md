
# 1. Model Overview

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
