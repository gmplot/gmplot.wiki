_class_ gmplot.**GoogleMapPlotter**(_center_lat, center_lng, zoom, map_type='', apikey='', \*\*kwargs_)

---

Plotter that draws on a Google Map.


* **Parameters**

    
    * **center_lat** – Latitude of the center of the map.


    * **center_lng** – Longitude of the center of the map.


    * **zoom** – Zoom level, where 0 is fully zoomed out. More info:
    [https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels](https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels)


    * **map_type** – (optional) Map type, as documented here:
    [https://developers.google.com/maps/documentation/javascript/maptypes](https://developers.google.com/maps/documentation/javascript/maptypes)


    * **apikey** – (optional) Google Maps API key.


    * **title** – (optional) Title of the HTML file.


    * **map_styles** – (optional) Map styles, as documented here:
    [https://developers.google.com/maps/documentation/javascript/style-reference](https://developers.google.com/maps/documentation/javascript/style-reference)


    * **tilt** – (optional) Tilt of the map upon zooming in:
    [https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.tilt](https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.tilt)


    * **scale_control** – (optional) Whether or not to display the Scale control:
    [https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.scaleControl](https://developers.google.com/maps/documentation/javascript/reference/map#MapOptions.scaleControl)


    * **fit_bounds** – (optional) Fit the map to contain the given bounds,
    as a dict of the form {‘north’:, ‘south’:, ‘east’:, ‘west’:}:
    [https://developers.google.com/maps/documentation/javascript/reference/map#Map.fitBounds](https://developers.google.com/maps/documentation/javascript/reference/map#Map.fitBounds)
