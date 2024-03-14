| status_code |                                    warning_message                                   |           valid_options          |
|:-----------:|:------------------------------------------------------------------------------------:|:--------------------------------:|
|     001     | One or more variables are dummies or categorical variables and will be disconsidered in exclusions set   | A list without dummy or categorical variables   |
|     002     | One or more variables are dummies or categorical variables and will be disconsidered as golden variables | A vector without dummy or categorical variables |
|     003     | One or more variables are dummies or categorical variables and will be disconsidered as variables to apply lag | A list without dummy or categorical variables |
|     004     | One or more lag variables may not be included due to minimum data points requirement, linear dependency or being removed during pre-processing | Lag list with fewer lags or dataset with more observations |
|     005     | No forecast period provided | Additional dates in dataset to perform forecast |
|     006     | Missing values in forecast period lead to shorter or no projections | Explanatory variables with projections |