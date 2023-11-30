## What is the model update module?

This is a module that allows users to update models (in the **forecast_pack**) obtained using FaaS scale modeling for a **new_data**. This means that specifications used initially will remain the same in the updated **forecast_pack**.

The first 25 models inside the provided **forecast_pack** will be updated, while maintaining their original order. However, if any model no longer converges, it will be removed from the outputted **forecast_pack**. Model combinations will be updated only when all models used to compose the combination could be properly updated. 

You can update one or more **forecast_pack**'s at a time, providing a **new_data** for each **forecast_pack**. The **new_data** should have all variables used in the original models, with the exact same names. Modeling done using lags can also be updated, as long as the dataset sent for update has the same variable names as the initial modeling.

Some initial checks are performed in the files sent via **run_update** before sending the request. If there is any inconsistency we will inform you in your **R** console.

## I) How it works

Once you have the **faas4i** package installed and loaded in your R session you will send the request for modeling using the function **run_update**. This function requires a few parameters, which we will go through on this page.

#### 1\) Pack List 
`pack_list`

The **pack_list** is a list with information about all packs to be updated. For each pack, we need its original **forecast_pack**, obtained in the FaaS modeling, and a **new_data**. 

* The **new_data** is a dataset with the same variables used for modeling to obtain the **forecast_pack**. It is very important that the variables have the same name, otherwise, functions will not be able to link them. 

  This dataset should include information that you want to use to update models, along with its history. It also means that you can update the model with longer or shorter datasets than the original, generating fit and forecasts for the new range of data. Though, you should keep in mind that shorter datasets may lead to convergence problems. 

  Outlier and seasonal dummies included within FaaS modeling pipeline will be automatically applied to the **new_data**, meaning that you only need to worry about providing the original variables. 

* The **forecast_pack** is the pack obtained in the FaaS modeling. 

<br>

#### 2\) Date Variable 
`date_variable`

Specify the name of the variable that contains the date information.
``` r
# The name of the columns which contains the dates
date_variable <- 'DATE_VARIABLE'
```

#### 3\) Date Format 
`date_format`

And the format that the date is represented (p.e 1993-05-06 would be %Y-%m-%d).

``` r
date_format <- '%Y-%m-%d'
```

#### Examples

##### Example 1

``` r
# Load a data frame with our data
dataset_1 <- readxl::read_excel("your_path/dataset_1.xlsx")

# Load forecast_pack with models
forecast_pack_1 <- readRDS("your_path/forecast_1_fs_pim.rds")

# Put it inside a list and name the list with the elements' name
pack1 <- list(forecast_pack = forecast_pack_1,
              new_data = dataset_1)
              
# Put the list inside the pack_list
pack_list <-  list(pack1)

# Also, specify the date variable and its format 
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d'
```

<br>

##### Example 2

``` r
# Load a data frame with our data
dataset_1 <- readxl::read_excel("your_path/dataset_1.xlsx")
dataset_2 <- readxl::read_excel("your_path/dataset_2.xlsx")
dataset_3 <- readxl::read_excel("your_path/dataset_3.xlsx")

# Load forecast_pack with models
forecast_pack_1 <- readRDS("your_path/forecast_1_fs_pim.rds")
forecast_pack_2 <- readRDS("your_path/forecast_2_fs_pmc.rds")
forecast_pack_3 <- readRDS("your_path/forecast_3_fs_pib.rds")

# Put each forecast pack and new dataset inside a list and name the 
# list with the elements' name
pack1 <- list(forecast_pack = forecast_pack_1,
              new_data = dataset_1)
pack2 <- list(forecast_pack = forecast_pack_2,
              new_data = dataset_2)
pack3 <- list(forecast_pack = forecast_pack_3,
              new_data = dataset_3)
              
# Put the list inside the pack_list
pack_list <-  list(pack1,
                   pack2,
                   pack3)

# Also, specify the date variable and its format 
# (must have the same name in all datasets)
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d'
```

<br>


#### 4\) Cross-validation update
`cv_update`

The parameter **cv_update** attains TRUE or FALSE. 

When **cv_update** is FALSE, the model coefficients are estimated using the original specification and the **new_data**. This model is then used to obtain the fitted and predicted values for the models. 

When **cv_update** is TRUE, the algorithm searches for additional outliers in the **new_data** (if **outlier_update** is TRUE), performs the cross-validation, and updates the accuracy measures (MAPE, WMAPE, MPE, and RMSE) for all models. Then, model coefficients are estimated using the original specification and **new_data**, which will be used to update the fitted and predicted values. When **cv_update** is TRUE, the user has the option to change some cross-validation parameters, namely: **n_steps**, **n_windows** and **cv_summary**. If these parameters are not specified, we keep the original ones.

#### 5\) Model Specifications
`model_spec'

Regardless of whether you are updating one or multiple packs, the **model_spec** follows the same logic. A list of desired modeling specification set by the user, for example: <br>
``` r
model_spec <- list(n_steps = 12,
                   n_windows = 12,
                   cv_summary = "mean",
                   fill_forecast = FALSE)
```
<br>
Since this is an update of existing models, there are a few parameters that you are allowed to change:

  - **fill\_forecast**: if TRUE, it enables forecasting explanatory
    variables in order to avoid NAs in future values;
    - A logical variable: TRUE or FALSE. 
    - Can be combined with **cv_update** set to TRUE or FALSE.

  - **n\_steps**: forecast horizon that will be used in the
    cross-validation (e.g for monthly series, 3 is equivalent to
    3 months ahead; 12, 12 months ahead,
    etc.);
    - n_steps should be an integer greater than or equal to 1. It is recommended that 'n_steps+n_windows-1' does not exceed 30\% of the length of your data. 
    - Can only be used with **cv_update** set to TRUE.

  - **n\_windows**: how many windows of ‘Forecast Horizon’ will
    be evaluated during cross-validation (CV);
    - n_windows should be an integer greater than or equal to 1. It is recommended that 'n_steps+n_windows-1' does not exceed 30\% of the length of your data. 
    - Can only be used with **cv_update** set to TRUE.

  - **cv\_summary**: determines whether ‘mean’ ou ‘median’ will be used
    to calculate the summary statistic of the accuracy measure over the
    CV windows;
     - Options: 'mean' or 'median'.
    - Can only be used with **cv_update** set to TRUE.

#### 6\) Outlier Update
`outlier_update`

The parameter **outlier_update** attains TRUE or FALSE. It can only receive TRUE when **cv_update** is TRUE. Default is TRUE when **cv_update** is TRUE, and FALSE otherwise.

It will allow for a new search for outliers ex-post in the ARIMA models and a ex-ante search for the Random Forest model.

#### 7\) Model breakdown
`breakdown`

The parameter **breakdown** can be set to TRUE, FALSE or vector with **row_id** of models to run breakdown (max of 3 models). If **breakdown** is TRUE, model breakdown will be calculated for the first 3 arima models. If **breakdown** is FALSE, model breakdown from previous modeling will be removed from **forecast_pack**.


#### 8\) Initial modeling date 
`base_dates`

The parameter **base_dates** attains TRUE or FALSE. Default is TRUE.

When **base_dates** is TRUE, update will be done considering the **new_data** starting from the same point as initial modeling (if possible). The pre-processing of model update and regular scale modeling might restrict the modeling period differently, so setting this parameter to TRUE is a guarantee that you will retain the same initial date as the modeling done in your **forecast_pack**. However, if **new_data** starts at a later date than the initial date of modeling in forecast_pack, this parameter will have no effect. 

If **base_dates** is FALSE, update will follow with all range of dates in **new_data**. This setting is of particular interest if you are purposefully increasing the modeling period. 

Default is TRUE when **cv_update** is TRUE and FALSE otherwise.

#### 9\) Project Name
`project_name`

Define a project name. A string with character and/or numeric inputs that should be at most 50 characters long. Special
characters will be removed.

#### 10\) Send job request

Once all files and parameters have been chosen, you can send the FaaS update request. We'll make a few validation checks and let you know if something needs your attention before proceeding. If everything is correct, we'll automatically send the request, and you will see a message with the status of your request in your console.

The default request is:
``` r
faas4i::run_update(pack_list = pack_list, date_variable = date_variable,
                   date_format = date_format, project_name = project_name, 
                   cv_update = FALSE, base_dates = TRUE, model_spec = list()) 
```
Keep in mind that it is always a good practice to name the arguments in the function. This way we guarantee that it is being sent exactly as expected. 

### Advanced Options
#### I\) Force Request 
`force_request`

The parameter **force_request** attains TRUE or FALSE. 

**Warning**: this is an advanced parameter that should be used with caution!

For each of the packs (**forecast_pack** and **new_data**) in the pack list, various checks for inconsistency are performed. If for some reason some of them fail, by default, we stop the request and print an error message. This is the default because **force_request = FALSE** is set. However, if you set **force_request = TRUE**, the request will be sent if at least one pack can be updated.

# Examples from the Help page:
``` r
## In order to run these examples, you will need to load your own forecast_pack's, which are
## the results of modeling run_models.

## EXAMPLE 1 - Updating one forecast_pack with cv_update = FALSE

# Load dataset and forecast_pack
# Load a data frame with our data
dataset_1 <- readxl::read_excel("your_path/inputs/dataset_1.xlsx")

# Load forecast_pack with models
forecast_pack_1 <- readRDS("your_path/forecast_1_fs_pim.rds")

# Put it inside a list and name the list with the elements' name
pack1 <- list(forecast_pack = forecast_pack_1,
              new_data = dataset_1)

# Put the list inside the pack_list
pack_list_ex1 <-  list(pack1)

# Also, specify the date variable and its format
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d' # or'%m/%d/%Y'

# Set Project Name
project_name <- "example_project"

# Send request
faas4i::run_update(pack_list = pack_list_ex1, date_variable = date_variable,
                   date_format = date_format, project_name = project_name,
                   cv_update = FALSE)

## EXAMPLE 2 - Using the same setup as example 1, but updating three forecast_packs at once

# Load datasets and forecast_packs
# Load data frames with our data
dataset_1 <- readxl::read_excel("your_path/dataset_1.xlsx")
dataset_2 <- readxl::read_excel("your_path/dataset_2.xlsx")
dataset_3 <- readxl::read_excel("your_path/dataset_3.xlsx")

# Load forecast_pack with models
forecast_pack_1 <- readRDS("your_path/forecast_1_fs_pim.rds")
forecast_pack_2 <- readRDS("your_path/forecast_2_fs_pmc.rds")
forecast_pack_3 <- readRDS("your_path/forecast_3_fs_pib.rds")

# Put each forecast pack and new dataset inside a list and name the
# list with the elements' name
pack1 <- list(forecast_pack = forecast_pack_1,
              new_data = dataset_1)
pack2 <- list(forecast_pack = forecast_pack_2,
              new_data = dataset_2)
pack3 <- list(forecast_pack = forecast_pack_3,
              new_data = dataset_3)

# Put the list inside the pack_list
pack_list_ex2 <-  list(pack1,
                       pack2,
                       pack3)

# Also, specify the date variable and its format
# (must have the same name in all datasets)
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d'

# Send request
faas4i::run_update(pack_list = pack_list_ex2, date_variable = date_variable,
                   date_format = date_format, project_name = project_name,
                   cv_update = FALSE)

## EXAMPLE 3 - Using the same setup as example 2, but allowing the accuracy measures
## to be updated by setting cv_update = TRUE, and also setting the full model_spec.
## Remember that all arguments in model_spec are optional.

# Modeling settings
model_spec <- list(fill_forecast = TRUE,
                   n_steps = 12,
                   n_windows = 12,
                   cv_summary = 'median')

# Send request
faas4i::run_update(pack_list = pack_list_ex2, date_variable = date_variable,
                   date_format = date_format, project_name = project_name,
                   cv_update = TRUE, model_spec = model_spec)
```