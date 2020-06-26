GoogleMapPlotter.**draw**(_file_)

---

Draw the HTML map to a file.


* **Parameters**

    **file** `str` – File to write to, as a file path.


Usage:

```python
import gmplot
apikey = '' # (your API key here)
gmap = gmplot.GoogleMapPlotter(37.766956, -122.438481, 13, apikey=apikey)
gmap.draw('map.html')
```



[[https://github.com/gmplot/gmplot/wiki//GoogleMapPlotter.draw.png | width = 100000px]]
