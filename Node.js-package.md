For an example how to import the `eAtlas` npm package, see the `tgve/app` repo. Following is a snippet of ReactJS from that repo:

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
