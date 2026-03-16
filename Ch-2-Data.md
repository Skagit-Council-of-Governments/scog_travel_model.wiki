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
trips per household, which is reasonable.[<sup>1</sup>](#footnotes) While the survey was
delayed from 2020 to 2021 to limit the impact of the pandemic, COVID-19
business restrictions, work-from-home policies, and reduced survey
participation likely influenced the household travel survey.

### Survey Re-processing for Income Imputation

While processing the survey to support this model development effort,
RSG found that 77 households refused to provide their household income,
corresponding to 27,306 weighted trips or 8% of total weighted trips.
RSG’s Travel Market Research team re-processed the survey using an
income imputation technique utilizing other household characteristics
and regional Census data to generally infer household income. This
imputed income was used in the trip rate estimation but ultimately
dropped from model trip generation for reasons discussed in section
[4.1](Ch-4-Household-Submodels#trip-production-rates).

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
<figcaption><p><span id="_Ref218601647" class="anchor"></span>Figure 1:
Zone System</p></figcaption>
<img src="./media/image5.png"
style="width:6.48472in;height:3.83611in" />
</figure>

Note that the zone system does not extend to the full Skagit County area, omitting Guemes, Cypress, Sinclair, and Vendovi Islands in the northwest corner of the county boundary and much of the area southeast of Clear Lake, including Lake Cavanaugh. 
Therefore, the number of occupied housing units in the model will not sum to the county total,
but these areas were accounted for in the socioconomic data allocation process. The sum of socioeconomic 
data allocated to "TAZ 0" outside of the model area is presented in [Table
2‑1](#table2-1).

<span id="table2-1" class="anchor"></span>Table 2‑1: Non-modeled Area
Socioeconomic Data Summary

|Statistic| Base Year<br/> <small>Sum Outside Modeled Area</small> |
|----------------------------|------:|
| **Total Housing Units**    | 2,413 |
| **Occupied Housing Units** | 1,188 |
| **Population**             | 2,620 |

## Road network

The model road network is shown in [Figure 2](#_Ref218601979) symbolized
by functional classification. The network was developed over previous
modeling efforts in PTV Visum software and reviewed by SCOG and RSG for
accurate speeds, functional class/link type, and number of traffic
lanes.

<figure>
<figcaption><p><span id="_Ref218601979" class="anchor"></span>Figure 2:
Model links by Functional Classification</p></figcaption>
<img src="./media/image4.png"
style="width:6.48472in;height:3.59407in" />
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
connectors in Anacortes where the network is particularly dense and
[Figure 4](#_Ref218602290) shows the centroid connectors in Mount
Vernon.

<figure>
<figcaption><p><span id="_Ref218602173" class="anchor"></span>Figure 3:
Centroid Connectors in Anacortes</p></figcaption>
<img src="./media/image6.png"
style="width:6.48472in;height:3.83611in" />
</figure>

<figure>
<figcaption><p><span id="_Ref218602290" class="anchor"></span>Figure 4:
Centroid Connectors in Mount Vernon</p></figcaption>
<img src="./media/image7.png"
style="width:6.48472in;height:3.83611in" />
</figure>

## Traffic Counts

Traffic count data was obtained from SCOG and WSDOT for 385 locations
along model links and spatially joined to network link identifiers. The
links with available count data are highlighted in red in [Figure
5](#_Ref218602433). The count data provides good coverage along state
routes and an enhanced density of counts in the urban centers of
Anacortes, Mount Vernon, Burlington, and Sedro-Woolley.

<figure>
<figcaption><p><span id="_Ref218602433" class="anchor"></span>Figure 5:
Traffic Count Locations</p></figcaption>
<img src="./media/image8.png" style="width:6.49236in;height:4.66389in"
alt="A map of a city AI-generated content may be incorrect." />
</figure>

## Passive OD Data (2019)

Passive origin-destination (OD) data is a term for observations of
millions of individual trips that can be harnessed for travel modeling
and forecasting and simply understanding travel patterns in a region,
which can be collected using several different methods. RSG’s passive
data team assembled a dataset of Location-based Services (LBS) device
location data, collected by smartphone applications, for devices seen
inside the Skagit region between September 3 and October 3, 2019.[<sup>2</sup>](#footnotes)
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
occupied housing units (households), and employment by sector was performed 
by consultant CAI for SCOG. After revising the zone system to better align with Census
boundaries, SCOG also revised these socioeconomic datasets. [Table
2‑2](#table2-2) summarizes the model socioeconomic inputs for each
scenario year.

<span id="table2-2" class="anchor"></span>Table 2‑2: Regional
Socioeconomic Data Summary

| Scenario      | Occupied Housing Units | Population | Employment |
|---------------|-----------:|-----------:|-----------:|
| **2022 Base** |     49,919 |    128,635 |     59,572 |
| **2045**      |     63,004 |    158,268 |     80,096 |
| **2050**      |     65,162 |    163,664 |     85,076 |



### Footnotes

1. Typical MPO model household trip rates range from 7.0 to 11.5
    trips per household according to [NCHRP Report 716 Travel Demand
    Forecasting: Parameters and Techniques (2012)](https://www.nationalacademies.org/read/14665).

2. RSG, prepared for Skagit Council of Governments. [Passive Data Overview: Technical Report.](documents/Skagit_Passive_Data_Overview.pdf) October 2020.