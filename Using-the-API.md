Is the service down? Experiencing issues? Please [create an issue](https://github.com/Timendus/paaldb/issues/new) and I will get back to you.

## Getting all locations

#### Request

```http
GET http://paaldb.timendus.com/api/locations
```

#### Result

An array of Location objects. This allows you to for example plot all locations on a map. The number of times this location is mentioned by different [[sources]] is added as an indication of how reliable the location is. The mention(s) may be stale though, so for now it's no guarantee that the location is really still valid.

```json
[
  {
    "id": "0b5ae78f-1937-417d-9906-46453a211123",
    "name": "Leidschendammerhout",
    "description": null,
    "latitude": "52.09751580",
    "longitude": "4.42545686",
    "fireHazard": "Normaal",
    "numberOfMentions": 5,
    "createdAt": "2019-09-11T11:55:05.000Z",
    "updatedAt": "2019-09-11T11:58:02.000Z"
  },
  {
    "id": "..."
  },
  {
    "id": "..."
  }
]
```

## Getting a specific location

#### Request

```http
GET http://paaldb.timendus.com/api/locations/<location id>
```

#### Result

The requested Location object, if it exists, with embedded how it's mentioned and by which [[sources]]. Note that mentions may have (slightly) different coordinates and [may be stale](#mentionstatus).

```json
{
  "id": "0b5ae78f-1937-417d-9906-46453a211123",
  "name": "Leidschendammerhout",
  "description": null,
  "latitude": "52.09751580",
  "longitude": "4.42545686",
  "fireHazard": "Normaal",
  "createdAt": "2019-09-11T11:55:05.000Z",
  "updatedAt": "2019-09-11T11:58:02.000Z",
  "Mentions": [
    {
      "id": "3a2159e1-4fdf-4c02-b163-c7b54a308dd5",
      "LocationId": "0b5ae78f-1937-417d-9906-46453a211123",
      "status": "Actief",
      "name": "Leidschendamerhout",
      "description": "<p>Leidschendammerhout (Zuid-Holland)</p>",
      "latitude": "52.09756000",
      "longitude": "4.42371230",
      "height": 692,
      "createdAt": "2019-09-11T11:54:59.000Z",
      "updatedAt": "2019-09-11T12:56:58.000Z",
      "SourceId": "bbe0d76c-cd1a-4b5f-9447-7f88e8d230b6",
      "Source": {
        "id": "bbe0d76c-cd1a-4b5f-9447-7f88e8d230b6",
        "name": "Staatsbosbeheer",
        "description": "<p>Open vuur (kampvuur) maken is niet toegestaan op/bij een Paalkampeerplek. Het is wel toegestaan om eten te koken/bereiden op een gasbrander of een campingstove (mits gesloten systeem). Er is bij Paalkamperen plek voor maximaal 3 kleine trekkerstenten, die je op kunt zetten binnen een straal van 10 meter vanaf de paal. Overnachten is gratis, maar je mag er niet langer dan 72 uur kamperen. Water moet je zelf meenemen, wil je de kampeerplek weer netjes achterlaten en, je  afval meenemen?</p>",
        "contact": "<a href='mailto:logerenbijdeboswachter@staatsbosbeheer.nl'>logerenbijdeboswachter@staatsbosbeheer.nl</a>, <a href=\"tel:030-6977749\">030-6977749</a>",
        "createdAt": "2019-09-11T11:54:59.000Z",
        "updatedAt": "2019-09-11T11:54:59.000Z"
      }
    }
  ]
}
```

## `Location.fireHazard`

Either:

* `null` (unknown)
* `Normaal` (normal, no warning)
* `Verhoogd` (high, a warning has been issued)

## `Mention.status`

Either:

* `Actief` (active) or
* `Verwijderd` (stale, or literally: removed)

## `description`

Fields can contain HTML for markup, mainly the `description` and `contact` fields. This HTML has been sanitised and can only contain the following HTML tags (and attributes):

* `h1`
* `h2`
* `h3`
* `p`
* `a` (attributes `href`, `title`. `target` is always `_blank`)
* `b`
* `i`
* `u`
* `br`
* `strong`
* `em`
* `img` (attributes `src`, `title`, `alt`)