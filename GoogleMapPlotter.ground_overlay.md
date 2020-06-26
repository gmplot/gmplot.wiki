GoogleMapPlotter.**ground_overlay**(_url, bounds, opacity=1.0_)

---

Overlay an image from a given URL onto the map.


* **Parameters**

    
    * **url** `str` – URL of image to overlay.


    * **bounds** `dict` – Image bounds, as a dict of the form `{'north':, 'south':, 'east':, 'west':}`.


* **Optional Parameters**

    **opacity** `float` – Opacity of the overlay, ranging from 0 to 1. Defaults to 1.0.


Usage:

```python
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter(37.766956, -122.438481, 12, apikey=apikey)

url = 'http://explore.museumca.org/creeks/images/TopoSFCreeks.jpg'
bounds = {'north': 37.832285, 'south': 37.637336, 'east': -122.346922, 'west': -122.520364}
gmap.ground_overlay(url, bounds, opacity=0.5)

gmap.draw("map.html")
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter.ground_overlay.png | width = 100000px]]
