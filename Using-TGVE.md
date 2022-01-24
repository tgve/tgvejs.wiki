This pages outlines the different ways to use the eAtlas.

## npm package

Some of variables that can be passed to an eAtlas app are (for the full list please see the [npm package](https://www.npmjs.com/package/eatlas) README file):

  - `data` valid geojson object.

  - `defaultURL` which returns a valid geojson object when `fetched`. It
    can be used to fetch CSVs which is converted to `geojson` by eAtlas
    after fetching.

  - `geographyURL` which returns a valid `geojson` dataset. If this
    variable is provided, data is fetched separately along with
    `defaultURL`, eAtlas uses the `geographyColumn` to join them. eAtlas
    does this oth on initialization and when `reset` button is pressed.

  - `geographyColumn` a column name which is shared between data return
    from `defaultURL` and `geographyURL`. This is the joining column
    that will result in dynamically generating `geojson` data for eAtlas
    to consume.

  - `column` if provided, and if the geometry is of particular type
    which would need a column, it would be used. Defaults on to the
    second column as often first column is an ID of sort.

None of the above is necessary and in the current release “Add data”
button will allow loading data into eAtlas.

## Using Docker

``` sh
# Dockerfile manages your npm/React build steps
# REACT_APP_MAPBOX_ACCESS_TOKEN is required but app should run
docker build -t eatlas .
# then bind plumber's default 8000 port to any of your choice
docker run -d -p 8000:8001 --name eatlas eatlas
```

Use your favourite document server (nginx for example) to proxy requests.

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

## Using npm

For an example how to import eAtlas npm package checkout the
[`eatlas-template`](https://github.com/layik/eatlas-template) repo
mentioned above. Following is a snipped of ReactJS from the
`eatlas-template` repo:

``` javascript
import React from 'react';
import Eatlas from 'eatlas';

import './App.css';

function App() {
  return (
    <Eatlas defaultURL={process.env.REACT_APP_DEFAULT_URL}/>
  );
}
```
