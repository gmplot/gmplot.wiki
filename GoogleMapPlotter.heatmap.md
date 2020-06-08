GoogleMapPlotter.**heatmap**(_lats, lngs, threshold=None, radius=10, gradient=None, opacity=0.6, maxIntensity=1, dissipating=True, precision=6, weights=None_)

---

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
