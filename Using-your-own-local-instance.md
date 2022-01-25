In this Wiki entry, you will see how you can run TGVE on your local
machine provided you have installed both
[R](https://cran.r-project.org/doc/manuals/r-release/R-intro.html) and
[NodeJS+NPM](https://www.npmjs.com/get-npm), to install them please see
their respective documentations.

## Using Docker

``` sh
# Dockerfile manages your npm/React build steps
# REACT_APP_MAPBOX_ACCESS_TOKEN is required but app should run
docker build -t eatlas .
# then bind plumber's default 8000 port to any of your choice
docker run -d -p 8000:8001 --name eatlas eatlas
```

Use your favourite document server (nginx for example) to proxy requests.
