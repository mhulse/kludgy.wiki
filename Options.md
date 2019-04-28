option | description | default
--- | --- | ---
`debug` | debug output and placeholder data | `0` (off)
`directory` | location of generated images and sidecar data | `panos/`, at module root
`fisheye` | if set, a fisheye image will be created | `random`
`key` | **required**, Google API key | `''` (empty string)

## `debug`

- `0`: Debug is turned off.
- `1`: Shows `console.log()` statements, and writes a log file
- `2`: Same as `1`, but uses placeholder data

When developing, use `2` so you can skip to sections of the code found in the main `index.js`. This allows you to comment out `debug` blocks in order to test that block’s particular functionality; for example:

```js
async getRandStreetView () {

  const o = this._options;

  // if (o.debug === 2)
  //   return require('./lib/data/randStreetView');
```

Now, for `getRandStreetView()`, that block of code will execute, and return real data, whilst other blocks will use placeholder data (as found in `./lib/data`).

## `directory`

## `fisheye`

You get both view types, but it will take longer.

## `key`
