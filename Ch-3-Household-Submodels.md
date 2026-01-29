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

<figure>
<img src="./media/hhsize-strat-curve.png" style="width:4.77379in;height:4.14065in" />
</figure>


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

<figure>
<img src="./media/income-strat-curve.png" style="width:4.77379in;height:4.14065in" />
</figure>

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

Table 3‑1: Number of Workers Model Parameters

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



## Vehicles Available per Household

Vehicles Available per Household is also determined using a multinomial
logit (MNL) model.

Table 3‑2: Number of Vehicles Model Parameters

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
<th><p>2 Vehicles</p>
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

Table 3‑3: Household Submodel Validation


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
