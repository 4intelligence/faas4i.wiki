Welcome to the faas4i wiki!

This package was designed to allow users to send requests for modeling and updates using FaaS via API.

## Installation

If you are a Linux user make sure the following libs are installed:
1)  ‘libcurl4-openssl-dev’
2)  ‘libxml2-dev’

Before you start this installation, make sure you have the package **remotes** installed in your machine

``` r
install.packages("remotes")
```
Since this is a private repo, it will be required to get a token
from github and, if you have access to this repo, you should be able to install 
this package on your machine. 

To get the token go to: https://github.com/settings/tokens. Click on 'generate personal token', add your password (if required) and define the scope 'repo'. You will need to add a note regarding that request and, after that, you will have a token ready to use. 

``` r
remotes::install_github("4intelligence/faas4i",auth_token = "74c5t845907e3f9a782bXXXXXXXXXXXXXXXXXXXX")
```
Don't forget to load the library and you are all set to start using the package!

``` r
library("faas4i")
```

## Authentication

Each user will need to setup the authentication using the function **login**. The function **login** will display a URI where 4CastHub's user email and password will be required, as well as the two-factor-authentication code.

``` r
faas4i::login()
## Once the url is printed, copy and paste it to your browser and follow with authentication
```

## Accessing projects

You can list all projects associated with your **user_email** with the function `list_projects`, and with the ID of the project of interest, you can use the function `download_zip` to download the project. 

Obs.: If you wish to clone this wiki through SSH key, use **git clone git@github.com:4intelligence/faas4i.wiki.git** in your terminal.

