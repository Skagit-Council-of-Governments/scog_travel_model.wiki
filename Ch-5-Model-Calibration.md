## Trip Generation Calibration

Trip Generation rates were estimated from survey data and adjusted as
described in section [4.1](Ch-4-Model-Parameters#trip-production-rates) above. During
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
trip length in miles. [Table 5‑1](#table5-1) presents the model
average trip length compared to trip lengths from the survey data and
obtained from Replica. Coincidence ratio refers to the overlap of TLFD
curves, with 0.8 or 80% overlap considered well calibrated. Because only
Skagit residents are included in the survey, this dataset is not
applicable to the External-Internal (XI) Work purpose representing non-residents 
commuting into Skagit County from outside the modeled region. Similarly, survey IX/XI
Non-Work and External-External (XX) trips do not capture all markets traveling through
Skagit County. Replica data for the model TAZs and external catchments was obtained 
to improve our understanding of these purposes.

<table>
<caption><p><span id="table5-1" class="anchor"></span>Table 5‑1:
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
while additional screenlines were added for calibration purposes. [Figure
7](#_Ref219460647) shows the location of 8 screenlines plus count locations in red.

<figure>
<figcaption><p><span id="_Ref219460647" class="anchor"></span>Figure 7:
Screenlines and Traffic Count Locations</p></figcaption>
<img src="./media/screenlines.png"
style="width:6.48472in;height:3.69514in" />
</figure>

[Table 5‑2](#_Ref219459967) compares the volume against the observed
counts for the 8 screenlines shown in the map above. Count coverage is critical to evaluating
screenlines as uncounted links effectively bypass the screenline. New
screenlines were created to ensure that screenlines iteratively improved
through calibration, however RSG ultimately relied on the trip lengths
and TLFD coincidence ratios to validate trip distribution.

<span id="table5-2" class="anchor"></span>Table 5‑2: Screenline
Results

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



## Network Adjustments

In some cases, centroid connectors were moved and model links
representing local streets were closed to traffic in Visum to balance
network detail with zone detail and improve calibration. SCOG staff also
reviewed the model network and made adjustments to ensure link
attributes such as speed limit, number of lanes, and functional
classification matched real-world conditions.
