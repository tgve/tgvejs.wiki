## Deployed instance

There is an instance of the TGVE at GitHub pages with [latest](https://www.npmjs.com/package/eatlas) version using which we can pass data source URLs to be parsed by the TGVE. The instance is at https://tgve.github.io/eatlas-template. You can pass your own geospatial data URL as `defaultURL=url` parameter as follows:

```sh
https://tgve.github.io/eatlas-template?defaultURL=https://raw.githubusercontent.com/layik/eatlas-data/main/casualties_100.geojson
```
You should see something like:
<img width="100%" src="https://user-images.githubusercontent.com/408568/145040206-7eb1b342-0898-45f6-afa7-5978ddd87dc5.png" alt="customise remote instnace" />


Likewise, you can embed it in an `iframe` like so (this Wiki is restricted to certain HTML elements excludes iframe):
```html
<iframe srce="https://tgve.github.io/eatlas-template" />
```
