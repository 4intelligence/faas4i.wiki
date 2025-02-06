Scale modeling performs an exhaustive search for best models in time series data, providing information about the fit of the best models, their cross-validation accuracy measures, and many other outputs that are usually of interest. Using the API to send the request allows for multiple requests at once, however, all datasets must contain data with the same frequency.

## I) How it works

Once you have the **faas4i** package installed and loaded in your **R** session you will send the request for modeling using the function **run_models**. This function requires a few parameters, which we will go through on this page.

#### 1\) Data List 
`data_list`

A list of datasets to perform modeling;

Since we are dealing with time series, the dataset *must contain a date column*. 

Moreover, you must name every list element after the Y variable name. However, it is not possible to have more than one Y (dependent) variable with same name in a **data_list**.

Obs: Variables names (column names) that begin with numeric characters
will be renamed to avoid computational issues. For example, variables
“32”, “156\_y”, “3\_pim” will be displayed as “x32”, “x156\_y” and
“x3\_pim” at the end of the process. To avoid this correction, do not
use variable names starting with numbers;

Later we will see two examples of data lists, one with 1 Y’s and the other with
multiple Y’s <br>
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
# Load the dataset
# Since this dataset is stored in the package, we can load it directly
dataset_1 <- dataset_1

# But you will need to do something similar to the line below when loading your own dataset
# dataset_1 <- readxl::read_excel("./inputs/dataset_1.xlsx")

# Put it inside a list (therefore, a 'data list')
# and name the list element with the name of the dependent variable
data_list <-list(dataset_1)
names(data_list) <- c("fs_pim")

# Also, specify the date variable and its format
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d' # or'%m/%d/%Y'
```

<br>

##### Example 2

``` r
# Load the dataset
# Since this dataset is stored in the package, we can load it directly,
# when loading your own dataset you will need to read it into your R session
dataset_1 <- dataset_1
dataset_2 <- dataset_2
dataset_3 <- dataset_3

# Put it inside a list and name the list element with the name of the dependent variable
data_list <-  list(dataset_1, dataset_2, dataset_3)
names(data_list) <- c("fs_pim", "fs_pmc", "fs_pib")

# Also, specify the date variable and its format
# (must have the same name in all datasets)
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d' # or'%m/%d/%Y'
```

<br>

#### 4\) **Model Specifications**
`model_spec`

Regardless of whether you are modeling one or multiple dependent variables, the **model_spec** follows the same logic. A list of desired modeling specifications by the user:

  - **n\_steps**: forecast horizon that will be used in the
    cross-validation (if 3, 3 months ahead; if 12, 12 months ahead,
    etc.);
    - It should be an integer greater than or equal to 1. Typically, 'n_steps+n_windows-1' should not exceed 50\% of the length of your data. 

  - **n\_windows**: how many windows the size of ‘Forecast Horizon’ will
    be evaluated during cross-validation (CV);
    - It should be an integer greater than or equal to 1. Typically, 'n_steps+n_windows-1' should not exceed 50\% of the length of your data. 

  - **log**: if TRUE apply log transformation to the data (only variables with all values greater than 0 will be log transformed);
     - A logical parameter: TRUE or FALSE. 

  - **seas.d**: if TRUE, it includes seasonal dummies in every
    estimation;
     - A logical parameter: TRUE or FALSE. 

  - **n_best**: number of best models to be chosen for each feature selection method;
     - It is usually set to 20. 

  - **accuracy\_crit**: which criterion should be used to measure the accuracy of the
    forecast during the CV;
     - Options: "MPE","MAPE", "WMAPE" or "RMSE".

  - **exclusions**: restrictions on features in the same model (which variables should not be included in the same model);
     - If none, 'exclusions = list()', otherwise it should receive a list containing vectors of variables (see advanced options below for examples).

  - **golden\_variables**: features that must be included in, at least,
    one model (separate or together);
    - If none, 'golden_variables = c()', otherwise it should be a vector with the golden variables (see advanced options below for examples).

  - **fill\_forecast**: if TRUE, it enables forecasting explanatory
    variables in order to avoid NAs in future values;
    - A logical parameter: TRUE or FALSE.

  - **cv\_summary**: determines whether ‘mean’ ou ‘median’ will be used
    to calculate the summary statistic of the accuracy measure over the
    CV windows;
     - Options: "mean" or "median".

  - **selection\_methods**: specifies which selection methods should be used for feature selection and
whether explanatory variables should be chosen in order to avoid collinearity;
    * **lasso**: TRUE if our method of feature selection using Lasso should be applied,
    * **rf**: TRUE if our method of feature selection using Random Forest should be applied, 
    * **corr**: TRUE if our method of feature selection using Pearson correlation filter should be applied, 
    * **apply.collinear**: TRUE if you wish that our feature selection avoids collinearity within the explanatory variables in the models - this is equivalent to setting **c("corr","rf","lasso","no_reduction")**. FALSE or **""** otherwise. 

  - **lags**: defines list of lags of explanatory variables to be tested in dataset. For example, if you wish to apply lags 1, 2 and 3 to the explanatory variables 'x1' and 'x2' from your dataset, this parameter should be specified as **lags = list("x1" = c(1,2,3), "x2" = c(1,2,3))**. However, if you wish to test lags 1, 2 and 3 for all explanatory variables in the dataset(s), you can define as **lags = list("all" = c(1,2,3))**. If, for example the user defines **lags = list("all" = c(1,2,3), "x1" = c(1,2,3,4,5,6)**, lags 1, 2 and 3 will be applied to all explanatory variables, except for 'x1', which lags 1 through 6 will be tested. The default is **lags = list()**.

  - **allowdrift**: if TRUE, drift terms are considered in arima models;
    - A logical parameter: TRUE or FALSE.

  - **allowoutliers**: if TRUE, the inclusion of outlier variables in models is allowed;
    - A logical parameter: TRUE or FALSE.

<br>

The critical and required input we expect from users are the cross-validations settings (**n\_steps** and
**n\_windows**). In this example, we set our modeling algorithm to perform a
cross-validation which will evaluate forecasts 1 step ahead (**n\_steps**), 12 times
(**n\_windows**). 

``` r
## EXAMPLE 1
model_spec <- list(n_steps = 1,
                   n_windows = 12)
```

If the user chooses not to specify the remaining parameters in the model_spec, we will use the default settings (see below). With the default settings, we’ll log transform the data and use proper seasonal dummies in every estimation. The accuracy criteria used to select the best models will be 'MAPE', and they will be summarized using the 'mean' across the CV windows. Missing in explanatory variables in the future values will **not** be filled in, and we will use all three feature selection methods available - Lasso, Random Forest and Correlation, while avoiding collinearity among explanatory variables in a model.

``` r
## Default settings
model_spec <- list(n_steps = <input>,
                   n_windows = <input>,
                   log = TRUE,
                   seas.d = TRUE,
                   n_best = 20,
                   accuracy_crit = "MAPE",
                   exclusions = list(),
                   golden_variables = c(),
                   fill_forecast = FALSE,
                   cv_summary = 'mean',
                   selection_methods = list(
                     lasso = TRUE,
                     rf = TRUE,
                     corr = TRUE,
                     apply.collinear = TRUE),
                   lags = list(),
                   allowdrift = TRUE,
                   allowoutliers = TRUE)
```
<br>

#### 5\) **User Model**
`user_model`

The definition of a model (or more than one) that user wants to see among the ARIMA models available in the plataform. The user can set the variables it wants in the model, the ARIMA order and the variables constraints.  
By default, the `user_model` parameter is an empty list, to define a user model it is necessary to create a list in which the list names are the response variable names and the values are lists of specifications, as described below.  
Each user model may contain the following parameters:  
- **vars**: A vector with the names of the explanatory variables the user wants in the customized model;  
- **order** (Optional): A vector with the ARIMA order (p, d, q) of the customized model. Such vector should always be of length 3, but the user can define as 'NA' the ARIMA terms that should be estimated freely, for example (NA, 1, NA) indicates that the ARIMA should be differencedbut `p` and `q` are free to be optimized. Users have the flexibility to specify all `p`, `d` and `q`, only `d` (in this case, `p` and `q` should be set to NA) or only `p` and `q` (in this case, `d` should be set to NA);
- **constraints** (Optional): A named list with the variables and constraints that the user wish to impose in the coefficients of this model. It is possible to set a specific value or a range of values, for 1 or more variables in **vars**;
  - At least one variable set on `vars` must be free of constraints;
  - It is also possible to add constraints to the intercept, which should be defined as the other variables, matching the name **intercept**;
  - If a constraint such as greater than 0 is needed, it can be defined as c(0, Inf), similarly, for constraints that are less than 0, the format is c(-Inf, 0).

```R
# defining an user_model for one Y
user_model <- list(
  "fs_pim" = list(
    list(
      "vars" = c("fs_rend_medio", "fs_taxa_desemprego", "fs_taxa_selic"),
      "order" = c(0, 0, 0),
      "constraints" = list(
        "fs_taxa_desemprego" = c(0, 1),
        "fs_taxa_selic" = c(0.5)
      )
    ) # user model 1 for dataset_1
  )
)

# defining an user_model for multiple Y
user_model <- list(
  "fs_pim" = list(
    list(
      "vars" = c("fs_rend_medio", "fs_taxa_desemprego", "fs_taxa_selic"),
      "order" = c(0, 0, 0),
      "constraints" = list(
        "fs_taxa_desemprego" = c(0, 1),
        "fs_taxa_selic" = c(0.5)
      )
    ), # user model 1 for dataset_1
    list(
      "vars" = c("fs_rend_medio", "fs_pmr_gasolina"),
      "order" = c(NA, 0, NA),
      "constraints" = list(
        "intercept" = c(0, 1),
        "fs_rend_medio" = c(0, Inf)
      )
    ), # user model 2 for dataset_1
  ),
  "fs_pmc" = list(
    list(
      "vars" = c("fs_icc", "fs_cambio_brl_uds", "fs_pib"),
      "order" = c(1, NA, 1),
      "constraints" = list(
        "fs_icc" = c(-Inf, 0),
        "fs_pib" = c(0.5)
      )
    ), # user model 1 for dataset_2
  )
)
```

<br>

#### 6\) Project Name
`project_name`

Define a project name. A string with character and/or numeric inputs that should be at most 50 characters long. Special
characters will be removed. 

``` r
project_name <- "example_project"
```

#### 7\) Send job request

Wants to make sure everything is alright? Though not necessary, you can validate your request beforehand by using the following function:

``` r
faas4i::validate_models(data_list = data_list, date_variable = date_variable, date_format = date_format,
                        model_spec = model_spec, project_name = project_name, user_model = user_model)
```
It will return a message indicating your specifications are correct or it will point out the arguments that need adjustment. 

Or you can simply send your modeling request. We'll take care of running the **validate_models** and let you know if something needs your attention before we proceeding. If everything is correct, we'll automatically send the request, and you will see a message with the status of your request in your console.

``` r
faas4i::run_models(data_list = data_list, date_variable = date_variable, date_format = date_format,
                   model_spec = model_spec, project_name = project_name, user_model = user_model)
```

## II) Advanced Options

In this section, we change some of the default values of the
**model\_spec**. *Only advanced users should edit them: make sure you
understand the implications before changing them.*

The accuracy criteria used to select the best models will be “RMSE”.
We’re not applying log transformation on data. Moreover, we also make
use of the **exclusions**, **golden\_variables**, **fill\_forecast**
and **cv\_summary** options:

``` r
## EXAMPLE 3
model_spec <- list(n_steps = 1,
                   n_windows = 12,
                   log = FALSE,
                   seas.d = TRUE,
                   n_best = 20,
                   accuracy_crit = "RMSE",
                   exclusions = list(c("fs_massa_real", "fs_rend_medio"),
                                     c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu")),
                   golden_variables = c("fs_pmc", "fs_ici"),
                   fill_forecast = TRUE,
                   cv_summary = 'median',
                   selection_methods = list(
                     lasso = TRUE,
                     rf = TRUE,
                     corr = TRUE,
                     apply.collinear = TRUE),
                   lags = list(fs_rend_medio = c(1,2,3),
                               fs_pmc = c(1,2,3)),
                   allowdrift = TRUE,
                   allowoutliers = TRUE)  
```

<br>

By setting **exclusions** this way, we restrict the models to not include
features/variables in a group together.
Pay attention to the following lines:

``` r
exclusions = list(c("fs_massa_real", "fs_rend_medio"),
                  c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu"))
```

This list implies that we will never see “fs\_massa\_real” and
“fs\_rend\_medio” in the same model. The same is true for the second
restriction group: we will never estimate models that simultaneously
include “fs\_pop\_ea”, with either “fs\_pop\_des” and “fs\_pop\_ocu”,
and so on.

There is still another way to set exclusions, suppose you would like to avoid
“fs\_massa\_real” and “fs\_rend\_medio” to enter in the same model and
also to run with any variable within “fs\_pop\_ea”, “fs\_pop\_des” and 
“fs\_pop\_ocu” group, but would not be a problem to see models with 
any of “fs\_pop\_ea”, “fs\_pop\_des” and “fs\_pop\_ocu” together. In other words,
you would like to avoid a variable (or more than one variable) to run with
a group of other variables, but there would be no restriction within this group.
In this example, an alternative would be to set:

``` r
exclusions = list(list("fs_massa_real", 
                       "fs_rend_medio",
                       c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu"))
```

<br>

With the **golden\_variables** argument, we can guarantee that at least
some of best models contain one or both of the ‘golden’ ones:

``` r
golden_variables = c("fs_pmc", "fs_ici")
```

<br>

With the **fill\_forecast** argument, we forecast explanatory variables
in order to avoid NAs in future values. Warning: For most variables, a
simple univariate ARIMA is used in this process. **Warning**: dummy
variables are not filled in, so NAs in their forecast set will not allow 
predictions of the variable of interest.

``` r
fill_forecast = TRUE
```

<br>

Regarding the **cv\_summary** argument: Should we calculate the summary
statistic of the accuracy measures using the mean or the median? The
**mean** is the most usual, however, the **median** is more robust to
outliers and might be a better statistic when you think that the cross
validation is affected by extreme situations, such as the Covid 19
pandemic.

``` r
cv_summary = 'median'
```

<br>

The **selection\_methods** determines feature selection algorithms that
will be used when it comes to big datasets (one with a large number of
explanatory features). More precisely, if the number of features in the
dataset exceeds 14, feature selection methods will reduce
dimensionality, guaranteeing the best results in a much more efficient
way. In this example, we turn off the Lasso method and work only with
Random Forest and the correlation filter approach. Notice that we have set 
'apply.collinear' to FALSE, this is the equivalent to specifying that there is no 
need to avoid collinearity within the explanatory variables in the models.

``` r
selection_methods = list(
  lasso = FALSE,
  rf = TRUE,
  corr = TRUE,
  apply.collinear = FALSE)
```

<br>

The **lags** defines list of lags of explanatory variables to be tested in dataset, in this example, we are considering lags 1, 2 and 3 for the variables 'fs_rend_medio' and 'fs_pmc'. Such lags will be called 'l1_fs_rend_medio', 'l2_fs_rend_medio', 'l2_fs_rend_medio', 'l1_fs_pmc', 'l2_fs_pmc' and 'l3_fs_pmc', if these names are not already in used within user's dataset.

``` r
lags = list(fs_rend_medio = c(1,2,3),
            fs_pmc = c(1,2,3))
```

<br>

#### Saving body locally
`save_local`

**Warning**: this should only be used for development purposes.

The parameter **save_local** is **NULL** by default, but can receive a directory where the body with modeling information should be saved.

When  **save_local** is not **NULL**, the modeling request is not sent, but otherwise, a base64 file is saved in the directory provided in **save_local**.

# Examples from Help page:
``` r
## EXAMPLE 1 - One dependent variable, basic model_spec
# 1) Load the dataset
# Since this dataset is stored in the package, we can load it directly
dataset_1 <- dataset_1

# But you will need to do something similar to the line below when loading your own dataset
# dataset_1 <- readxl::read_excel("./inputs/dataset_1.xlsx")

# Put it inside a list (therefore, a 'data list')
data_list_ex1 <-list(dataset_1)
names(data_list_ex1) <- c("fs_pim")

# Also, specify the date variable and its format
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d' # or'%m/%d/%Y'

# 2) Basic Modeling Setup
model_spec_ex1 <- list(n_steps = 1,
                       n_windows = 12)
# 3) Set Project Name
project_name <- "example_project"


# Send request
faas4i::run_models(data_list = data_list_ex1, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex1,
                   project_name = project_name)

## EXAMPLE 2 - suppose you want to use same setup and model_spec as example 1,
## but sending the request for multiple dependent variables at once.
## Notice the way the data_list is defined.

# 1) Load the dataset
# Since this dataset is stored in the package, we can load it directly,
# when loading your own dataset you will need to read it into your R session
dataset_1 <- dataset_1
dataset_2 <- dataset_2
dataset_3 <- dataset_3

# Put it inside a list and name the list element with the name of the dependent variable
data_list_ex2 <-  list(dataset_1, dataset_2, dataset_3)
names(data_list_ex2) <- c("fs_pim", "fs_pmc", "fs_pib")

# Also, specify the date variable and its format
# (must have the same name in all datasets)
date_variable <- "DATE_VARIABLE"
date_format <- '%Y-%m-%d' # or'%m/%d/%Y'

# Send request

faas4i::run_models(data_list = data_list_ex2, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex1,
                   project_name = project_name)

## Advanced options
## EXAMPLE 3 - suppose you want to use same setup as example 1, but
## with a different model_spec.
## Notice the way the exclusions and golden_variables are defined.
## For this example we are changing the default for some parameters,
## some of them are advanced options, so make sure you understand their
## implications before using.

model_spec_ex3 <- list(n_steps = 1,
                      n_windows = 12,
                      log = FALSE,
                      seas.d = TRUE,
                      n_best = 20,
                      accuracy_crit = "RMSE",
                      exclusions = list(c("fs_massa_real", "fs_rend_medio"),
                                        c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu")),
                      golden_variables = c("fs_pmc", "fs_ici"),
                      fill_forecast = TRUE,
                      cv_summary = 'median',
                      selection_methods = list(
                        lasso = TRUE,
                        rf = TRUE,
                        corr = TRUE,
                        apply.collinear = TRUE),
                      allowdrift = TRUE,
                      allowoutliers = TRUE)

# Send request
faas4i::run_models(data_list = data_list_ex1, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex3,
                   project_name = project_name)

## EXAMPLE 4 - suppose you want to use same setup as example 1, but
## with a different setup for the exclusions in model_spec.

## Suppose you would like to avoid “fs_massa_real” and “fs_rend_medio”
## to enter in the same model and also to run with any variable within
## “fs_pop_ea”, “fs_pop_des” and “fs_pop_ocu” group, but would not be a
## problem to see models with any of “fs_pop_ea”, “fs_pop_des” and
## “fs_pop_ocu” together. In other words, you would like to avoid a
## variable (or more than one variable) to run with a group of other
## variables, but there would be no restriction within this group.

model_spec_ex4 <- list(n_steps = 1,
                       n_windows = 12,
                       exclusions = list(list("fs_massa_real",
                                              "fs_rend_medio",
                                              c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu"))))

# Send request
faas4i::run_models(data_list = data_list_ex1, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex4,
                   project_name = project_name)

## EXAMPLE 5 - suppose you want to use same setup as example 1, but
## testing some lags of explanatory variables, while including them as
## exclusions, golden_variables and also using in user_model.

## In the example below lags 1, 2 and 3 will be tested for the variable 'fs_rend_medio',
## and 1 and 3 for the variable 'fs_pop_ocu'. If you wish to include a lag as a golden_variable
## or in a list of exclusions, you can do so by using the following structure:
## 'l<lag number>_<variable name>', as shown in the model_spec below.

model_spec_ex5 <- list(n_steps = 1,
                       n_windows = 12,
                       exclusions = list(c("fs_pop_ea", "fs_pop_des", "fs_pop_ocu",
                                           "l1_fs_rend_medio","l2_fs_rend_medio",
                                           "l3_fs_rend_medio")),
                       golden_variables = c("l1_fs_pop_ocu"),
                       lags = list("fs_rend_medio" = c(1,2,3),
                                   "fs_pop_ocu" = c(1,3)))
user_model <- list(
    "fs_pim" = list(
           list("vars" = c("fs_massa_real", "l1_fs_pop_ocu")),
           list("vars" = c("fs_rend_medio"))))

# Send request
faas4i::run_models(data_list = data_list_ex1, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex5,
                   project_name = project_name, user_model = user_model)

## EXAMPLE 6 - suppose you want to use same setup as example 2, but
## with customized models for dataset_1 and dataset_3.

## Suppose you want 2 customized models for dataset_1 and 1 customized model
## for dataset_3

user_model <- list(
  "fs_pim" = list(
    list(
      "vars" = c("fs_ici", "fs_pmc", "fs_pop_des"),
      "order" = c(NA, 0, NA),
      "constraints" = list("intercept"= c(3), "fs_ici"= c(0, Inf), "fs_pmc"= c(-1, 1))
    ),
    list(
      "vars" = c("fs_ici", "fs_pmc"),
      "order" = c(1, 1, 1),
      "constraints" = list("fs_ici"=c(0.5))
    )
  ),
  "fs_pib" = list(
    list(
      "vars" = c("fs_ici", "fs_pim", "fs_pop_ea"),
      "order" = c(NA, NA, NA),
      "constraints" = list("intercept"= c(0), "fs_ici"= c(0, Inf), "fs_pim"= c(-1, 1))
    )
  )
)
# Send request
faas4i::run_models(data_list = data_list_ex2, date_variable = date_variable,
                   date_format = date_format, model_spec = model_spec_ex5,
                   project_name = project_name, user_model = user_model)
```