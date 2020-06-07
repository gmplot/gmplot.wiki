#### GoogleMapPlotter.ground_overlay(url, bounds, opacity=1.0)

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
