## Run this code

```
$ cd kludgy/
$ npm install
$ npm run example
```

After a few minutes, these files (name is variable) will be generated in `kludgy/panos/`:

- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW.json`, log data for debug purposes
- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW_-79.4681015,-112.08719639999998.url`, internet link to the Google Map’s Earth View of found panorama
- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW.url`, internet link to the Google Map’s Street View of found panorama
- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW_tiny-planet.jpg`, [tiny planet](https://en.wikipedia.org/wiki/Stereographic_projection#Photography) image
- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW_big-sky.jpg`, big sky image
- `AF1QipPqBndZj8MPlPOEparuPAZPir9o3qRzJadp4XuW.jpg`, [equirectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) image of street view

**Note:** In order for this code to set your desktop background, you must be focused on an active desktop; in other words, don’t run this code in full screen mode, and don’t navigate to other desktops/full-screen apps while this code is running (or, more precisely, setting your desktop).

## Options

If you want to adjust options, edit: `kludgy/test/example.js`

See [[Options]] for more info.

### Debugging

When developing, use `debug: 2` so you can skip to sections of the code found in the main `index.js`. This allows you to comment out `debug` blocks in order to test that block’s particular functionality; for example:

```js
async getRandStreetView () {

  const o = this._options;

  // if (o.debug === 2)
  //   return require('./lib/data/randStreetView');
```

Now, for `getRandStreetView()` in the above code example, that block of code will execute, and return real data, whilst other blocks will use placeholder data (as found in `./lib/data`).