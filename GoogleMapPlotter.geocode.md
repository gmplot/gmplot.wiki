_classmethod_ GoogleMapPlotter.**geocode**(_location, apikey=''_)

---

Return the lat/lng coordinates of a location string.

Requires [Geocoding API](https://console.cloud.google.com/marketplace/details/google/geocoding-backend.googleapis.com).


* **Parameters**

    **location** `str` – Location or address of interest, as a human-readable string.


* **Optional Parameters**

    **apikey** `str` – Google Maps [API key](https://developers.google.com/maps/documentation/javascript/get-api-key).



* **Returns**

    `(float, float)` – Latitude/longitude coordinates of the given location string.





Usage:

```python
import gmplot
apikey = '' # (your API key here)
location = gmplot.GoogleMapPlotter.geocode('Versailles, France', apikey=apikey)
print(location)
```

```python
-> (48.801408, 2.130122)
```
