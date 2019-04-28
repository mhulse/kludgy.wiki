option | description | values | default
--- | --- | --- | ---
`debug` | debug output and placeholder data | number `0`, `1`, `2` | `0` (off)
`directory` | location of generated images and sidecar data | n/a | `panos/`, at module root
`fisheye` | if set, a fisheye image will be created | string `both`, `big-sky`, `tiny-planet`, `random` | `random`
`key` | **required**, Google API key | n/a | `''` (empty string)

## `debug`

- `0`: Debug is turned off.
- `1`: Shows `console.log()` statements, and writes a log file
- `2`: Same as `1`, but uses placeholder data

## `directory`

This is where images will be generated. The default location is in the module’s root directory.

A more useful location might be a DropBox directory (so you can share it across machines), or, a directory in `~/Pictures`.

**Related:** [[Desktop pictures]]

## `fisheye`

You get both view types, but it will take longer.

## `key`
