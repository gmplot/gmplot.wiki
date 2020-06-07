# Welcome to gmplot’s documentation!


### class gmplot.GoogleMapPlotter(center_lat, center_lng, zoom, map_type='', apikey='', \*\*kwargs)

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



#### directions(origin, destination, \*\*kwargs)
Display directions from an origin to a destination.


* **Parameters**

    
    * **origin** – Origin, as a latitude/longitude tuple.


    * **destination** – Destination, as a latitude/longitude tuple.


    * **travel_mode** – (optional) Travel mode, as an uppercase string. Defaults to ‘DRIVING’.


    * **waypoints** – (optional) Waypoints, as a list of latitude/longitude tuples.


More info: [https://developers.google.com/maps/documentation/javascript/directions](https://developers.google.com/maps/documentation/javascript/directions)


#### draw(file)
Create the HTML file (which includes one Google Map and all elements to be rendered).


* **Parameters**

    **file** – File to write to, as a file path.



#### get()
Return the HTML map as a string (which includes one Google Map and all elements to be rendered).


#### ground_overlay(url, bounds, opacity=1.0)

* **Parameters**

    
    * **url** – URL of image to overlay.


    * **bounds** – Image bounds, as a dict of the form {‘north’:, ‘south’:, ‘east’:, ‘west’:}.


    * **opacity** – (optional) Opacity of the overlay, expressed as a number between 0 and 1. Defaults to 1.


Usage:

```
import gmplot
gmap = gmplot.GoogleMapPlotter(37.766956, -122.438481, 13)
bounds = {'north':37.832285, 'south': 37.637336, 'east': -122.346922, 'west': -122.520364}
gmap.ground_overlay('http://explore.museumca.org/creeks/images/TopoSFCreeks.jpg', bounds)
gmap.draw("my_map.html")
```

More info: [https://developers.google.com/maps/documentation/javascript/groundoverlays#introduction](https://developers.google.com/maps/documentation/javascript/groundoverlays#introduction)


#### heatmap(lats, lngs, threshold=None, radius=10, gradient=None, opacity=0.6, maxIntensity=1, dissipating=True, precision=6, weights=None)
Plot a heatmap.


* **Parameters**

    
    * **lats** – List of latitudes.


    * **lngs** – List of longitudes.


    * **threshold** – (optional) (Deprecated; use maxIntensity instead.)


    * **radius** – (optional) Radius of influence for each data point, in pixels.


    * **gradient** – (optional) Color gradient of the heatmap, as an array of CSS color strings.


    * **opacity** – (optional) Opacity of the heatmap, ranging from 0 to 1.


    * **maxIntensity** – (optional) Maximum intensity of the heatmap.


    * **dissipating** – (optional) True to dissipate the heatmap on zooming, False to disable dissipation.


    * **precision** – (optional) Number of digits after the decimal to round to for lat/lng values. Defaults to 6.


    * **weights** – (optional) List of weights corresponding to each data point.


More info: [https://developers.google.com/maps/documentation/javascript/reference/visualization#HeatmapLayerOptions](https://developers.google.com/maps/documentation/javascript/reference/visualization#HeatmapLayerOptions)


#### scatter(lats, lngs, color=None, size=None, marker=True, c=None, s=None, symbol='o', \*\*kwargs)
Plot a collection of points on the map.


* **Parameters**

    
    * **lats** – List of latitudes.


    * **lngs** – List of longitudes.


(any of the following parameters can either be a single value or a list corresponding to each point)


* **Parameters**

    
    * **color/c** – (optional) Color of plotted points.


    * **size/s** – (optional) Size of plotted points (symbols only).


    * **marker** – (optional) True to plot points as markers, False to plot them as symbols.


    * **symbol** – (optional) Shape of the plotted points (symbols only).


    * **title** – (optional) Title of plotted points (markers only).


    * **label** – (optional) Label of plotted points (markers only).


    * **precision** – (optional) Number of digits after the decimal to round to for lat/lng values. Defaults to 6.
