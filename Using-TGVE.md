## Using R package

The application is a fully decoupled R + JavaScript two tier application
which is built on top RStudio’s plumber APIs using an R package called
[geoplumber](https://github.com/ATFutures/geoplumber), which is not yet on CRAN. That means it is an R powered backend API (think Flask in Python) and a ReactJS front end. In future the R backend may be replaced with other choices of backend such as
Python or NodeJS.

Once the dependencies of `geoplumber` and particularly the NodeJS system
dependencies are all in place. An example of visualizing R’s `sf` object
format in `geoplumber` using eAtlas is as simple as following lines:

``` r
# installing the R package from github requires 
# R package devtools
devtools::install_github("ATFutures/geoplumber")
# load the libray
library(geoplumber)
# create new project at temporary directory called `reprex`
p = file.path(tempdir(),"reprex")
gp_create(p)
# making it the working directory
setwd(p)
# build the application (front-end)
gp_build()
# gp_explore uses eAtlas by default
gp_explore()
```

In RStudio you should now be able to see something like following
screenshot:
<img width="100%" alt="RStuio viewer showing eAtlas" src="https://user-images.githubusercontent.com/408568/81685038-9452c100-944f-11ea-946c-795ef70791b3.png">

You can also use the "full-template" repository to run on your local/production environment:
https://github.com/tgve/full-template.

Here are some additional R instructions that for running the app using `geoplumber`; not sure how they relate to the above:

  - (optional) will be looking for a Mapbox API key, having obtained a
    Mapbox API key in `.env.local` file using variable name:
    `REACT_APP_MAPBOX_ACCESS_TOKEN = 'API_KEY'`

  - change the `PRD_URL` in the `Constants.js` file to `localhost:8000`.
    Default value is `https://layik.github.io/eAtlas` for this repo to
    publish on GitHub pages.

Then you can run

``` r
library(geoplumber)
gp_plumb()
```

visit `localhost:8000`
