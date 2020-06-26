GoogleMapPlotter.**directions**(_origin, destination, \*\*kwargs_)

---

Display directions from an origin to a destination.

Requires [Directions API](https://console.cloud.google.com/marketplace/details/google/directions-backend.googleapis.com).


* **Parameters**

    
    * **origin** `(float, float)` – Origin, in latitude/longitude.


    * **destination** `(float, float)` – Destination, in latitude/longitude.


* **Optional Parameters**

    
    * **travel_mode** `str` – [Travel mode](https://developers.google.com/maps/documentation/javascript/directions#TravelModes). Defaults to ‘DRIVING’.


    * **waypoints** `[(float, float)]` – Waypoints to pass through.


Usage:

```python
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter(37.766956, -122.438481, 13, apikey=apikey)

gmap.directions(
    (37.799001, -122.442692),
    (37.832183, -122.477914),
    waypoints=[
        (37.801036, -122.434586),
        (37.805461, -122.437262)
    ]
)

gmap.draw('map.html')
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter.directions.png | width = 100000px]]
