This code uses the Google Maps API to locate a random Google Maps Street View; because of this, a Google Maps API key is required.

Go here:

- [Get API Key](https://developers.google.com/maps/documentation/javascript/get-api-key)

Click the “Get Started” button.

**OR**, visit:

- [Google Cloud Platform Console](https://console.cloud.google.com/apis/credentials)

And follow the steps here:

- [Detailed guide](https://developers.google.com/maps/documentation/javascript/get-api-key#detailed_guide)

Once you have a Google Maps API key, duplicate `kludgy/test/key-example.js` and name it as `key.js`, then replace the example key with your newly-created one; for example:

```js
module.exports = '<your-api-key>';
```

**OR:**

If you are running the [Kludgy CLI](https://github.com/mhulse/kludgy-cli) (recommended for end-users), pass your key using the `-k` switch:

```bash
$ kludgy -d="~/Dropbox (Personal)/panos"  -f=both -k="<Google Maps API key>" --debug=1
```