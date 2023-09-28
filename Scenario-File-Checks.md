## File Check List

### File format (`test_column()`)

The name and number of the columns are corresponding to the expected format:

| origin_date | scenario_id | target | horizon | location | output_type | output_type_id | value | age_group |
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|


The order of the column is not important but it should contain the
expected number of columns with each name correctly spelled.
*Remarks:*If one column is missing, the submission test will directly
stop and return an error message without running all the other tests.


### Scenario Information (`test_scenario()`)

 * The ID of the scenarios are corresponding to the expected 
 ID of the expected round without any typo.

 
### Column "origin_date" (`test_origindate()`) 

 * The `model_projection_date` column contains:
     * one unique date value in the `YYYY-MM-DD` format.
     * the date in the submission file is matching the date in the name of the 
     file.
     * the date in the submission file matching the projection starting date.
 
### "sample" information (`test_sample()`)

-   The `output_type_id` column should only contain integer values between 1 and
    100 (included).

-   The submission should contain a unique sample identifier for each
    scenario/target/location (age_group) combination.
 
### "cdf" information

If the submission contains "cdf" value only,

-   The `output_type_id` column contains the expected Epiweek values, noted
in the EWYYYYWW format.

-   The submission should contain a unique sample identifier for each
    scenario/target/location (age_group) combination.

### Quantiles information and value (`test_quantile()`) 

If the submission contains quantiles value only,

 * The submission file should contains quantiles matching the expected quantiles 
 value: 
```
0.010 0.025 0.050 0.100 0.150 0.200 0.250 0.300 0.350 0.400 0.450 0.500
0.550 0.600 0.650 0.700 0.750, 0.800 0.850 0.900 0.950 0.975 0.990 
```
 
 * Two additional **optional** quantiles have been added to 
 the list: `0` and `1`. These 2 quantiles are not required. 
 
 * For each target/scenario/location/age_group group, the value increases with the 
 quantiles. For example, for the 1st week ahead of target X for the location Y
 and for the scenario A, if quantile `0.01`= "5" than quantile `0.5` should be 
 equal or greater than "5".
 
### Value and Types information (`test_val()`)
 
 * Each type/type_id/target/scenario/location/(age_group, etc.) group combination
 has one unique value projected. For example: only 1 value for sample `1`, location `US`, 
target `inc hosp`, horizon `1`, age group `0-130` and, scenario `A`)
 
 * The projection contains only values greater than or equal to 0
 
 * For each target name/scenario/location/age_group group (except locations `66` (Guam), 
 `69` (Northern Mariana Island), `60` (American Samoa), `74` (US. Minor Outlying 
 Islands)), the whole projection does not contain only 1 unique value. For 
 example, the projection for the incidence cases for one location and for one
 scenario does not contain only one unique value for the whole time series. **
 As there is a possibility that 0 death or case might be projected, the 
 submission will still be accepted if the test failed but it will return a 
 warning message asking to verify the projection.**
 
 *Each projected value cannot by greater than the population
 size of the corresponding geographical entity. **As an individual can be 
 reinfected, the submission will still be accepted if the test failed but it
 will return a warning message asking to verify the projection.**

 
### Target information and value (`test_target()`) 
 
 * The target are corresponding to the target name as expressed in the SMH 
 Github README and wiki files: `"inc death"`, `"cum death"`, `"inc hosp"`, `"cum hosp"`,
 `"peak time hosp"`, `"peak size hosp"`. 
 
 * The submission file contains projections for all the required targets. **The 
 submission file will be accepted if some targets are missing, but will return a
 warning message and the submission might not be included in the Ensembles**
 
 * Each `target_end_date` should correspond to the end of the epiweek 
 (Saturday) and should correspond to the expected value. For example, if the 
  start date is defined as : "Start date for scenarios: January 9, 2022", than
  the `1 wk ahead` should be `"2022-01-15"`, `2 wk ahead` should be 
  `"2022-01-22"`, etc.
 
 * The submission file contains projection for an expected number of week. **If 
 the file contains more projected weeks than expected, the submission will still
 be accepted, but will return a warning message and the additional weeks will 
 not be included in the visualization on the SMH website. If the file contains less 
 projected weeks than expected, the submission might still be accepted, but will 
 return an error message and might not be included in the Ensembles**
 
|Round|Minimal number of weeks| Maximal number of weeks|
|:---|:---:|:---:|
|1 (round 1 2022-2023)|42|42|
|2|29|29|
|3|26|26|
|4 (round 1 2023-2024)|39|39|
 
### Column "location" (`test_location()`)
 
 * The submission should contains projection by location, the 'location' column 
 contains the location FIPS number as available in the 
 [location table](https://github.com/midas-network/covid19-scenario-modeling-hub/blob/master/data-locations/locations.csv) 
 in the SMH GitHub Repository. If the FIPS number are missing a trailing zero, 
 the submission will be accepted but a warning message will be returned.
 
*Remarks: *If a submission file contains only state level projection (one or 
multiple), the `location` column might be automatically identify as numeric even
if it was submitted in a character format. In this case, a warning message will
be automatically print on the validation but, please feel free to ignore it. 

### Column "age_group" (`test_agegroup()`)

-   The submission should contain a column `age_group` with values
    defined as `<AGEMIN>-<AGEMAX>`, <AGEMIN> cannot be equal or greater
    than <AGEMAX>.

-   The submission should either contain one age group `0-130` or
    multiple age groups adding to `0-130` + the overall value for the
    age group `0-130`.

-   For the target requiring only specific age group(s), no additional
    age group is provided in the submission file (information should be
    provided via the `js_def` parameter). **If additional age group are
    provided, a warning will be returned and the additional information
    might not be integrated in the analysis and visualization.**

*Remarks:* These tests are only run if the submission contains an
`age_group` column. If an age_group value is not in the expected format
(`<AGEMIN>-<AGEMAX>`) , some tests are skipped (802, 303, 805).


*Remarks:* These tests are only run if the submission contains a
`sample` column.

## File Checks Running Locally

Each submission will be validated using the `validate_submision()`
function from the [SMHvalidation R package](https://github.com/midas-network/SMHvalidation/).
The package is currently only available on GitHub, to install it please follow
the next steps:

```{r}
install.packages("remotes")
remotes::install_github("midas-network/SMHvalidation", 
                        build_vignettes = TRUE,
                        ref = "main") 
```

or it can be manually installed by directly cloning/forking/downloading the 
package from GitHub.

To load the package, execute the following command:

```{r}
library(SMHvalidation)
```
The package contains a `validate_submission()` function allowing the user to check their SMH submissions locally. 

To validate round 1 2023-2024 data, please use the SMHvalidation package version 0.0.2 (last version).

### Prerequisite

To test a submission file, the function requires multiple parameters:

* `path`: path to the submission file(s). The SMHvalidation package contains multiple examples
 files that can be used to test the function. Please refer to the package documentation for 
 more information
* `js_def`: path to a JSON file containing the round specific and scenario information, 
 following the [Consortium of Infectious Disease Modeling Hubs standard](https://github.com/Infectious-Disease-Modeling-Hubs/schemas)
* `lst_gs`: named list of data frames containing the observed data. 
We highly recommend to use the output of the `pull_gs_data()` function as input.
This function will generate the output in the expected format with the expected 
data. For more information, please do `?pull_gs_data()`. This parameter can be 
set to `NULL` is no observed data comparison is required. 
* `pop_path`: path to a table containing the population size of each 
geographical entities by FIPS (in a column "location") and by location name. 

### Run the Validation

Run without testing against observed data:

```
js_def <- "https://raw.githubusercontent.com/midas-network/flu-scenario-modeling-hub/main/hub-config/tasks.json"
pop_path <- "https://raw.githubusercontent.com/midas-network/flu-scenario-modeling-hub/main/data-locations/locations.csv"
lst_gs <- NULL
validate_submission("PATH/TO/SUBMISSION", js_def, lst_gs, pop_path)
```
If you want to test a previous round's submission:

As the submission file format has been updated starting round 1 2023-2024 (September 2023), the latest
version of the validation will not run on previous file format. To use the validation
on submission before round 1 2023-2024 please use the `SMHvalidation` package version 0.0.0.9.

## File Visualization Running Locally (only for quantiles values)

The [SMHvalidation R package](https://github.com/midas-network/SMHvalidation/) contains plotting functionality to output a plot of each location and target, with all scenarios and observed data incorporated.

To run this visualization locally:

```
generate_validation_plots(path_proj = "PATH/TO/SUBMISSION", lst_gs=NULL , save_path=getwd(), y_sqrt = FALSE, plot_quantiles = c(0.025, 0.975))
```