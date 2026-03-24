## Trip Production Rates

RSG initially estimated trip rates directly from household travel survey
data. The Home-based Work rates estimated from the household survey are
largely similar to the calibrated rates. Adjustments were made to ensure
only households making work trips were included in the dataset.

The Home-based Other trip rate was initially estimated from household
survey data for cross-classified households by size and income. However,
there was a weak and illogical relationship between income and
trip-making behavior in the survey data. Households with annual incomes less 
than $50,000 made about the same number of HBO trips at 3.5 per day while 
households earning between $50,000 and $75,000 made more than 5.1 HBO trips per day.
Households earning greater than $75,000, which is the majority of households 
in the region, made only 4 trips per day. While we would typically expect higher-income
households to make more trips than lower-income households, pandemic effects may 
have impacted these rates. During the pandemic, higher-income households could have 
avoided making unnecessary trips or shifted to grocery and food delivery, reducing 
HBO trip-making. At the same time, work from home policies were widely adopted. 
The survey shows about 7% of households making less than $75,000 had a worker with the 
option to work from home at least 2 days per week while 24% of households making more 
than $75,000 had a worker with this option. Households with any worker who had the 
option to work form home made about 0.5 fewer HBO trips per day overall. For households 
making less than $75,000, those with a work from home option made 1.5 fewer HBO trips per 
day. For households making greater than $75,000, there was no difference in HBO trips 
regardless of work from home status. Thus, work from home policies do not explain the 
lack of trip-making by higher-income households as this option was available to more 
higher-income households but had a bigger impact on trip-making for lower-income 
households. This disconnect between income and behavior prompted a shift 
to cross-classified rates using household size and vehicles available, because we found 
more logical relationships where larger households with sufficient vehicles for each adult 
made more trips.

RSG initially estimated Non-Home-based trips separately on Work tours
and on Other tours to add more granularity to the non-Home-based trips
and provide a better linkage among work trips separately from non-work
trips. However, the relationship between income and trip-making also
affected the estimation of NHB-Other trips. Aggregating the
Non-Home-based trips into one dataset and a single NHB purpose yielded
rates that aligned with our expectations.

The final calibrated trip rates are applied per cross-classified
household. [Table 4‑1](#table4-1) lists the daily Home-based Work
person trips per household by number of workers. [Table
4‑2](#table4-2) lists the daily Home-based Other person trips per
household based on household size and number of vehicles available,
where the number of vehicles does not exceed the number of persons.
[Table 4‑3](#table4-3) lists the daily Non-Home-based person trips
per household, also by household size and number of vehicles.

<span id="table4-1" class="anchor"></span>Table 4‑1: HBW Calibrated
Trip Rates

| Household Workers | Daily HBW Person Trips |
|-------------------|------------------------|
| Zero Workers      | 0                      |
| 1 Worker          | 0.64                   |
| 2 Workers         | 1.41                   |
| 3+ Workers        | 2.73                   |



<span id="table4-2" class="anchor"></span>Table 4‑2: HBO Calibrated
Trip Rates

| HH Size       | Zero Vehicles | 1 Vehicle | 2 Vehicles | 3+ Vehicles |
|---------------|---------------|-----------|------------|-------------|
| **1 Person**  | 1.439         | 2.237     |            |             |
| **2 Person**  | 3.577         | 4.661     | 3.094      |             |
| **3 Person**  | 0.325         | 3.705     | 3.232      | 3.232       |
| **4+ Person** | 0.325         | 4.375     | 7.223      | 8.879       |



<span id="table4-3" class="anchor"></span>Table 4‑3: NHB Calibrated
Trip Rates

| HH Size       | Zero Vehicles | 1 Vehicle | 2 Vehicles | 3+ Vehicles |
|---------------|---------------|-----------|------------|-------------|
| **1 Person**  | 3.560         | 2.204     |            |             |
| **2 Person**  | 1.608         | 2.105     | 2.765      |             |
| **3 Person**  | 0.316         | 3.993     | 3.551      | 3.551       |
| **4+ Person** | 0.316         | 2.494     | 4.201      | 5.132       |



During calibration a factor of 0.9 was applied to trips produced in
rural zones outside of an urban growth area and a factor of 1.3 was
applied in urban zones to account for differences in travel behavior.

## Trip Attraction Rates

In prior versions of the model, SCOG used attraction rates by employment
category for the PM Peak hour based on ITE’s Trip Generation Report[<sup>3</sup>](#footnotes)
for a PM Peak assignment. To update to a daily trip generation model,
RSG applied daily adjustment factors by trip purpose to scale these peak
hour rates up to a daily rate. The factors were developed by balancing
the attractions to the new model’s daily person trip productions. The
adjustment factors and resulting effective rates are shown in [Table
4‑4](#table4-4).

<span id="table4-4" class="anchor"></span>Table 4‑4: Current Model
Effective Daily Trip Attractions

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


## External Trip Model

External trips are generated as vehicle trips matching traffic counts at
the external stations using Replica data to derive the share of trips by
purpose. Workers who live within Skagit County and commute to another county
compose the Internal-External (IX) work trip market while non-residents 
form the External-Internal (XI) work trip market. The internal 
ends of IX and XI trips are generated using trip rates borrowed from the 
SRTC model developed for Spokane. [Table 4‑5](#table4-5) describes the 
production and attraction calculations for internal-external travel.

<table>
<caption><p><span id="table4-5" class="anchor"></span>Table 4‑5:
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

The b and c parameters are listed in [Table 4‑6](#table4-6).
Internal trip parameters were estimated from the household travel survey
while external trip parameters were estimated from Replica data. Model
trip lengths are compared to survey and Replica data in section
[5.2](Ch-5-Model-Calibration#trip-distribution-calibration).

<span id="table4-6" class="anchor"></span>Table 4‑6: Gravity Model
Parameters

| Trip Purpose       | B Parameter | C Parameter |
|--------------------|------------:|------------:|
| **HBW**            |      -1.096 |           0 |
| **HBO**            |        -1.2 |     -0.0572 |
| **NHB**            |     -0.0284 |      -0.235 |
| **IX Work**        |        -2.5 |        0.05 |
| **XI Work**        |        -3.8 |        0.09 |
| **XI/IX Non-Work** |        -3.8 |       0.112 |



## Time of Day and Directional Factors

The temporal distribution and direction (leaving vs. arriving at home)
of trips observed in the household travel survey was used to develop
factors to split trips into time of day periods and by direction. The
daily trips are split into each time period and by direction using the
shares in [Table 4‑7](#table4-7). For example, 21% of daily
Home-based Work trips leave home in the AM period and 28% arrive home in
the OP period. Non-Home-based trips are equally split by direction.
[Table 4‑8](#table4-8) lists the same factors for the
internal-external trip purposes.

<table style="width:95%;">
<caption><p><span id="table4-7" class="anchor"></span>Table 4‑7:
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
<caption><p><span id="table4-8" class="anchor"></span>Table 4‑8:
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
Skagit Travel Survey*[<sup>4</sup>](#footnotes) for each trip purpose to convert person trips
to vehicle trips. Occupancy is the average number of occupants per
vehicle trip, calculated as the total number of person trips divided by
total vehicle trips. These mode share and occupancy factors are listed in [Table
4‑9](#table4-9). External trips are generated as vehicle trips and
do not use these factors.

<span id="table4-9" class="anchor"></span>Table 4‑9: Auto Mode
Share and Occupancy by Trip Purpose

| Trip Purpose | Survey Auto Mode Share | Survey Auto Occupancy |
|--------------|-----------------------:|----------------------:|
| HBW          |                 0.9652 |                1.0310 |
| HBO          |                 0.8705 |                1.4900 |
| NHB          |                 0.8927 |                1.2259 |


For external trips, auto occupancies were developed from Replica data to
report total model person trips in the model summary. The external
vehicle trips are multiplied by the auto occupancies in [Table
4‑10](#table4-10) to derive person trips. These rates were developed
from a combination of household travel survey and Replica data.

<span id="table4-10" class="anchor"></span>Table 4‑10: External Trip
Auto Occupancy Factors

| Purpose           | Auto Occupancy |
|--------------------|----------------|
| **IX and XI Work** | 1.03           |
| **IX/XI Non-Work** | 1.5            |
| **External-External (XX)** | 1.8    |



## Assignment Parameters

The final step in a trip-based model is to assign the demand to the
model network to estimate network traffic flows and network travel
conditions such as travel time. Network assignment is a mathematical
problem expressed as a travel cost optimization problem for each OD pair
on a model network. Most assignment algorithms are based on Wardrop's
first principle which simply states that at equilibrium not a single
driver may change paths without incurring a greater travel impedance.

### Link Capacities

The model carries forward 30 link types from the prior model with variations 
for functional class and capacity in vehicles per lane, per hour. Each link
type is associated with a specific Volume Delay Function (VDF) that is
used to calculate congested mid-link travel time and delay given
assigned demand over link capacity. The Link Types are grouped by
functional class, capacity, and VDF parameters in [Table
4‑11](#table4-11). The A and C parameters are inputs to the volume
delay function described below.

<table style="width:100%;">
<caption><p><span id="table4-11" class="anchor"></span>Table 4‑11:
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
<th>A parameter</th>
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
1](#eq1). As with all static user equilibrium assignment
models, assigned demand may exceed link capacity, resulting in
increasingly excessive delay on heavily traveled links. The feedback
mechanism allows for trip distribution to react to these delays
potentially shifting trips to alternate destinations with shorter
congested travel times.

<span id="eq1" class="anchor"></span>Equation 1: Conical
Volume Delay Function

``` math
{t_{cur} = t_{0}\left( 2 + \sqrt{a^{2} \times (1 - sat)^{2} + b^{2}} - a \times (1 - sat) - b \right)}
```

``` math
{b = \frac{2a - 1}{2a - 2}}
```

``` math
{sat = \ \frac{q}{q_{\max} \times c}}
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

In most cases, the model uses turn delays carried forward from the 
prior SCOG model. At nodes where turns are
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
<figcaption><p><span id="_Ref64468550" class="anchor"></span>Figure 6:
VISUM Junction Editor showing Turn Capacities and
Delays</p></figcaption>
<img src="./media/image9.png" style="width:4.77379in;height:4.14065in" />
</figure>

#### Two-way Stop Control

Intersection nodes with two-way stop traffic control use node capacity.
For these nodes, the capacity defined in Turn Standards is 9999 and
effectively ignored. The procedure sequence selects two-way stop nodes
and sets the node capacity to 2x the highest capacity of the adjacent
links. To apply two-way stop control, the user should ensure that the 
minor link approaches with stop signs shouldhave the “TModel delay link 
for turns” set to 1. Other approaches should have this attribute set to 0.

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


### Footnotes

3. [ITE Trip Generation](https://www.ite.org/technical-resources/topics/trip-and-parking-generation/)
4. RSG, prepared for Skagit Council of Governments. [2021 Skagit Travel Survey: Final Report.](./documents/Skagit_HTS_Final_Report_Methodology_Analysis_CLEAN.pdf) June 2022.