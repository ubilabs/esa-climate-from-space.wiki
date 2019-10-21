# Layer Details

```json
{
  "id": "layer1",
  "type": "tiles|image",
  "minZoom": 0,
  "maxZoom": 10,
  "url": "https://storage.googleapis.com/esa-cfs-storage/foo/bar/{time}/{z}/{x}/{y}.png",
  "rectangle": ["west", "south", "east", "north"],
  "colorMap": "tbd", 
  "timestamps": ["2019-10-18T14:44:19Z", "2019-11-22T14:44:19Z"],
  "timeFormat": {
    "year": "numeric",
    "month": "numeric",
    "day": "numeric",
    "hour": "numeric",
    "minute": "numeric",
    "second": "numeric"
  }
}
```

## Notes

* `colorMap`: predefined functions, or just min and max values?
* `timeFormat`: see https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat
