The importers live in [`tasks/importers`](https://github.com/Timendus/paaldb/tree/master/tasks/importers). Each [[source|Sources]] has its own file in this directory that defines where to find the information and how to transform the data into a format that the PaalDB database can store.

An importer basically has one job: export an object with a `run` method that returns a `Promise` that always resolves.

```javascript
module.exports.run = () => Promise.resolve();
```

But because all importers need to do pretty much the same inside this promise, we have standardised this. We have helpers that define a DSL that you can use to declaratively define the source.

## Helpers

Depending on your source format, select the right helper:

* `import-helpers/xml` parses input using the compact form of [xml-js](https://www.npmjs.com/package/xml-js)
* `import-helpers/html` parses input using [html-node-parser](https://www.npmjs.com/package/node-html-parser)
* `import-helpers/json` parses input using `JSON.parse`.

## Using the DSL

With these helpers, the most basic KML importer looks like this:

```javascript
const xmlImporter = require('../../util/import-helpers/xml');

module.exports = xmlImporter({
  task: __filename, // Required

  // The URL to GET, this should be a string
  url:  "https://www.somesource.com/link-to-kml-file",

  // Collect source information
  // This function should return an object with these three properties:
  source: xml => ({
    name:        "My Source Name",
    description: xml.kml.Document.description._text, // Or you can hardcode this
    contact:     "<a href='https://www.somesource.com/contact/'>Contact form for My Source</a>"
  }),

  // Collect the locations we mention
  // This function should return an array of objects, one for each location
  mentions: xml => xml.kml.Document.Folder.Placemark.map((p) => {
    const [lon, lat] = p.Point.coordinates._text.split(',');

    // Minimum set of properties for a location:
    return {
      name:        p.name._text,
      latitude:    lat,
      longitude:   lon
    }
  })
});
```

You can do the same thing to fetch a website and collect information from that using `import-helpers/html` ([Staatsbosbeheer](https://github.com/Timendus/paaldb/blob/master/tasks/importers/staatsbosbeheer.js) is a good example here) or to fetch data from a JSON endpoint using `import-helpers/json`.

### Advanced features

#### Pagination

```javascript
const jsonImporter = require('../../util/import-helpers/json');
const array        = require('../../util/array');

module.exports = jsonImporter({

  // ...

  // This source uses pagination. Fetch all pages untill we have all locations
  nextUrl: json => json.meta.next ? `${root}${json.meta.next}` : false,

  // Reduce the responses to one array with locations
  combineResponses: responses => array.flatten(responses.map(r => r.objects)),

  // The `source` and `mentions` functions are now called with the combined response

  // ...

});
```

#### Mentions spread over multiple URLs

```javascript
const htmlImporter = require('../../util/import-helpers/html');

module.exports = htmlImporter({

  // ...

  // Information on the different locations is spread over a lot of pages
  // Find or generate the URLs for the different pages:
  mentionUrls: html => html.querySelectorAll('nav li a')
                           .map(a => a.attributes.href),

  // The `mentions` function is now called for each of these URLs and should
  // return an array of objects each time, that will be combined in the end.

  // ...

});
```

#### Sources using a different map projection

PaalDB uses WGS84 projection internally for all coordinates. If your source uses something else you can specify that and it will be converted using [proj4](https://www.npmjs.com/package/proj4).

```javascript
module.exports = xmlImporter({

  // ...

  // This source provides coordinates in this projection
  projection: 'EPSG:25832',

  // The `mentions` function may now return `latitude` and `longitude` properties
  // in EPSG:25832 projection, which will automatically get converted.

  // ...

});
```

### All properties

```javascript
{
  task:       'string', // The name of this task, should be __filename
  url:        'string', // What to GET first
  projection: 'string', // The projection the source uses, if not WGS84 [optional]

  // For pagination
  nextUrl: (data) => 'string' || false,    // Receives the result from the last GET, provides the next url or `false` to stop [optional]
  combineResponses: (array) => 'whatever', // Receives all the results and may combine those [optional]

  // To define the source
  source: (data) => ({}), // Receives the result(s) and returns a source object

  // For mentions spread across pages
  mentionUrls: (data) => ['string', 'string'], // Receives the result(s) and may return an array of additional urls to GET [optional]

  // To define the mentions
  mentions: (result, {source, url}) => [{}, {}] // Receives the result(s), the source object and the first url or the mentionUrl and should return an array of mention objects. May be called multiple times.
}
```

### Source fields

```javascript
{
  name:        "A name that should never change",
  description: "A description of your source, which may change over time",
  contact:     "<a href='https://www.somesource.com/contact/'>A link to a contact form</a> or e-mail address or phone number where we can reach whoever manages the content of the source"
}
```

### Mention fields

```javascript
{
  // Required
  name:        "The name of the place",
  latitude:    50.1234567,  // Latitude and longitude
  longitude:   6.1234567,   // as either number or string

  // Optional
  externalId:  12345, // Identifier that you can map to for the next import, string or integer
  date:        Date.parse('date'), // When did the source last confirm this location?
  link:        "http://site.com/page/id", // Deep link to the location on the source's website
  description: "A longer <b>description</b>, may contain (some) HTML",
  
  properties: {
    hasShelter:   true || false,  // Properties of the location, which
    hasFireplace: true || false,  // are all optional. See other importers
    hasToilet:    true || false,  // for all existing properties, and use
    fireAllowed:  true || false,  // those first.
    // and many more options
  }
}
```