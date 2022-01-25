The Turing Geovisualisation Engine (TGVE or eAtlas) is a web-based,
interactive visual analytics tool for geospatial data analysis, built
using R and JavaScript/React, that can be used as a complete
server-client application or just as a front-end stand-alone
application. The visual views and interaction mechanisms designed
into the tool is underpinned by empirically-informed guidelines around
visualization design and techniques from Geographic Information Science
(GIScience). Additionally, techniques from geographic information science (GIScience) and related domains are used
to implement automatic aggregation of temporal and
spatial data.

## Key components

| Component | Repo |
| ---- | ---- |
| Node.js package | [tgve/eAtlas](https://github.com/tgve/eAtlas) |
| R package | [tgve/tgver](https://github.com/tgve/tgver) |
| Application template | [tgve/app](https://github.com/tgve/app) |

TGVE can also be used from [Python](https://github.com/tgve/app/blob/main/docs/python-flask.md).

<img width="100%" alt="eAtlas screen shot" src="https://user-images.githubusercontent.com/408568/76419738-c46edc80-6398-11ea-8bbe-496394f90adc.png">

## Example applications

As researchers at the University of Leeds, we have vast amount of data
which require scalable solutions such as the eAtlas. One of these is
SPENSER. To dive into the dataset read this short blogpost [here](https://layik.github.io/spenser).

### SPENSER

The application is served from an 8GB Ubuntu server from Germany on
hosting company Hetzner’s datacenter. The deployment is all done in
Docker and any chance in data can be fully automated.

``` r
# knitr::include_url("https://geospenser.com/index.html")
```

To see SPENSER visit: [www.geospenser.com](https://geospenser.com)

### SaferActive

See [SaferActive home page](https://saferactive.github.io/).

## Roadmap

The current version of the app has limited functionality. However, these are
on the horizon:

  - Multiple layers: Currently adding data replaces what is already in
    the application.

  - Smarter filtering: currently the filtering relies on matching
    key-value pairs, this can be extended to ranges and more. One other
    area of filtering is spatial filtering. The required
    packages/libraries are there and there is already a basic example of
    filtering “lines” implemented.

  - Basic data wrangling: one of the showcases “hard-coded” in the
    application does a simple conversion of seconds to minutes column to
    generate meaningful
    [isochrones](https://en.wikipedia.org/wiki/Isochrone_map).

  - Reconsider `geojson` as the central data format of the application
    and how buffer (unit arrays) can boost performance of eAtlas.

  - More configuration options, for disabling the sidebar, defining sidebar contents, and customizing the default visualizations.

### Development plan

See the vignette called
[dev-plan](https://tgve.github.io/tgver/articles/dev-plan.html) for details.

## Contributing

See the TGVE [Contributor Code of Conduct](https://github.com/tgve/tgver/blob/master/CODE_OF_CONDUCT.md).

## Package Status

This package is part of ongoing research at the University of Leeds, is provided “as is” and is likely to be changed without
warning to meet the research needs of the University.

## Funding

The project is led by Dr [Nik
Lomax](https://environment.leeds.ac.uk/geography/staff/1064/dr-nik-lomax)
and Dr [Roger
Beecham](https://environment.leeds.ac.uk/geography/staff/1003/dr-roger-beecham)
and funded by the EPSRC via The Alan Turing Institute's AI for Science and
Government Programme, grant number EP/T001569/1.
