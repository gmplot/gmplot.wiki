_class_ gmplot.**GoogleMapPlotter**(_lat, lng, zoom, map_type='', apikey='', \*\*kwargs_)

---

Plotter that draws on a Google Map.


* **Parameters**

    
    * **lat** `float` – Latitude of the center of the map.


    * **lng** `float` – Longitude of the center of the map.


    * **zoom** `int` – [Zoom level](https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels), where 0 is fully zoomed out.


* **Optional Parameters**

    
    * **map_type** `str` – [Map type](https://developers.google.com/maps/documentation/javascript/maptypes).


    * **apikey** `str` – Google Maps [API key](https://developers.google.com/maps/documentation/javascript/get-api-key).


    * **title** `str` – Title of the HTML file (as it appears in the browser tab).


    * **map_styles** `[dict]` – [Map styles](https://developers.google.com/maps/documentation/javascript/style-reference). Requires [Maps JavaScript API](https://console.cloud.google.com/marketplace/details/google/maps-backend.googleapis.com).


    * **tilt** `int` – [Tilt](https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.tilt) of the map upon zooming in.


    * **scale_control** `bool` – Whether or not to display the [scale control](https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.scaleControl). Defaults to False.


    * **fit_bounds** `dict` – Fit the map to contain the given bounds, as a dict of the form
    `{'north':, 'south':, 'east':, 'west':}`.


Usage:

```python
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter(37.7670, -122.4385, 13, apikey=apikey, map_type='hybrid')
gmap.draw("map.html")
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter.png | width = 100000px]]

Further customization and [styling](https://developers.google.com/maps/documentation/javascript/styling):

```python
import gmplot

apikey = '' # (your API key here)
bounds = {'north': 37.967, 'south': 37.567, 'east': -122.238, 'west': -122.638}
map_styles = [
    {
        'featureType': 'all',
        'stylers': [
            {'saturation': -80},
            {'lightness': 30},
        ]
    }
]

gmplot.GoogleMapPlotter(
    37.766956, -122.438481, 13,
    apikey=apikey,
    map_styles=map_styles,
    scale_control=True,
    fit_bounds=bounds
).draw("map.html")
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter_Styled.png | width = 100000px]]
