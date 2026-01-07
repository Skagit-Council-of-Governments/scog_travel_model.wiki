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
