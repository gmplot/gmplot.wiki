#### GoogleMapPlotter.ground_overlay(url, bounds, opacity=1.0)
Overlay an image from a given URL onto the map.

For more info, see [Google Maps](https://developers.google.com/maps/documentation/javascript/groundoverlays#introduction).


* **Parameters**

    
    * **url** (*str*) – URL of image to overlay.


    * **bounds** (*dict*) – Image bounds, as a dict of the form `{'north':, 'south':, 'east':, 'west':}`.


    * **opacity** (*float*) – (optional) Opacity of the overlay, expressed as a number between 0 and 1. Defaults to 1.


Usage:

```
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter(37.766956, -122.438481, 12, apikey=apikey)
bounds = {'north': 37.832285, 'south': 37.637336, 'east': -122.346922, 'west': -122.520364}
gmap.ground_overlay('http://explore.museumca.org/creeks/images/TopoSFCreeks.jpg', bounds)
gmap.draw("map.html")
```



![image](./_build/GoogleMapPlotter.ground_overlay.png)
