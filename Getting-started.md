This document outlines the different ways to use the eAtlas.

### npm package

Current release is in beta for testing of the limited functionality and
API offered by the codebase. Just like this source code, for now the
package is released under `layik`’s account.

### R

The whole application is a
[geopumber](https://github.com/ATFutures/geoplumber) app. That means it
is an R powered backend API (think Flask in Python) and a ReactJS front
end.

To build the frontend, from an R console:

``` r
library(geoplumber)
gp_build()
```

To run the app using `geoplumber`, tha front-end is built using
`geoplumber` and therefore:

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

### Docker for production

Repo contains Dockerfile for production. Again remember to change the
production URL.

``` sh
# Dockerfile manages your npm/React build steps
# REACT_APP_MAPBOX_ACCESS_TOKEN is required but app should run
docker build -t eatlas .
# then bind plumber's default 8000 port to any of your choice
docker run -d -p 8000:8001 --name eatlas eatlas
```

Use your favourite document server (nginx for example) to proxy requets
(more later hopefully).

