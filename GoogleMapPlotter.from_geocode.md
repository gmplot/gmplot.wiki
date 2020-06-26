_classmethod_ GoogleMapPlotter.**from_geocode**(_location, zoom=13, apikey=''_)

---

Initialize a GoogleMapPlotter object using a location string (instead of a specific lat/lng location).

Requires [Geocoding API](https://console.cloud.google.com/marketplace/details/google/geocoding-backend.googleapis.com).


* **Parameters**

    **location** `str` – Location or address of interest, as a human-readable string.


* **Optional Parameters**

    
    * **zoom** `int` – [Zoom level](https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels), where 0 is fully zoomed out. Defaults to 13.


    * **apikey** `str` – Google Maps [API key](https://developers.google.com/maps/documentation/javascript/get-api-key).



* **Returns**

    `GoogleMapPlotter`


Usage:

```python
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter.from_geocode('Chiyoda City, Tokyo', apikey=apikey)
gmap.draw("map.html")
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter.from_geocode.png | width = 100000px]]
