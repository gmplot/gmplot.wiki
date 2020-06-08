GoogleMapPlotter.**scatter**(_lats, lngs, color=None, size=None, marker=True, c=None, s=None, symbol='o', \*\*kwargs_)

---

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
