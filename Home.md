Welcome to the tashkent-night-map wiki!

    I first came up with creating the night map of my home city after I saw the work of a Kazakh data-scientist(I can't remember his nickname on GitHub) who plotted the map of Almaty. Then, driven by amazement and curiosity, I decided to experiment on my own. Working with geography-related data at the age of 16 seemed to be as interesting as unpacking Lego sets at the age of 7.

    Before starting, I was familiar with the very basics of Python. I understood how to import packages, define functions, work with loops and specific data types. However, I had no experience in working with such libraries as osmnx or numpy. That's when the daily tutorials on YouTube, articles on W3Schools and exercises on HackerRank became very helpful. 

    During the process, I would occasionally turn to AI for the help, whether I needed to quickly find an appropriate function in a package or optimize their use. The development took place in PyCharm, where I downloaded matplotlib for plotting everything, osmnx for uploading the street network, numpy for working with coordinates and LineCollection from matplotlib.collections for the faster generation:

```python
import osmnx as ox
import matplotlib.pyplot as plt
import numpy as np
from matplotlib.collections import LineCollection
```

The first part involved uploading the graph of all roads of the city. Then I assigned the basic levels thickness to various levels of roads: the higher was the importance of a road, the thicker it would be on the map. 

```python
G = ox.graph_from_place("Tashkent, Uzbekistan", network_type="all", simplify=True)
_, edges_gdf = ox.graph_to_gdfs(G)

def get_primary_highway_type(hwy):
    if isinstance(hwy, list):
        return hwy[0]
    return hwy

width_map = {
    "motorway": 0.9,
    "trunk": 0.8,
    "primary": 0.7,
    "secondary": 0.55,
    "tertiary": 0.45,
    "residential": 0.3,
    "service": 0.25,
}

```
Then I denoted the function for calculating the thickness of every line that was uploaded. If the road type is undefined, 0.25 is given as a standard value. Then we add the thickness levels to the roads(edges_gdf) that we got in the first step:

```python
def compute_linewidth(row):
    h = row.get("highway", None)
    if h is None:
        return 0.25
    ht = get_primary_highway_type(h)
    return width_map.get(ht, 0.25)

edges_gdf["lw"] = edges_gdf.apply(compute_linewidth, axis=1)

```
We create the 12*12 black square as the background and assign yellow as the color for roads to imitate street lights:

```python
fig, ax = plt.subplots(figsize=(12, 12), facecolor="black")
ax.set_facecolor("black")
yellow = "#FFEA00"

```
The following steps involve drawing all the roads.

I grouped the roads by their thickness and extract the geometry of lines:

```python
for lw_group, subset in edges_gdf.groupby(np.round(edges_gdf["lw"], 3)):
    if subset.empty:
        continue
    # Getting the list of coordinate arrays (every geometry can be LineString or MultiLineString)
    segments = []
    for geom in subset.geometry:
        if geom is None:
            continue
        # MultiLineString -> iterating by parts
        try:
            geoms = geom.geoms
        except Exception:
            geoms = [geom]
        for part in geoms:
            coords = np.asarray(part.coords)
            if len(coords) >= 2:
                segments.append(coords)

    if not segments:
        continue

```

In the same loop, I created the effect of night lights and very thin main lines for all roads so that I could get the effect of neon:

```python
    lc_back = LineCollection(segments,
                             linewidths=lw_group * 3,
                             colors=yellow,
                             alpha=0.06,
                             linestyles='solid',
                             capstyle='round',
                             joinstyle='round')
    ax.add_collection(lc_back)

    # основная линия
    lc_main = LineCollection(segments,
                             linewidths=lw_group * 1.0,
                             colors=yellow,
                             alpha=1.0,
                             linestyles='solid',
                             capstyle='round',
                             joinstyle='round')
    ax.add_collection(lc_main)

```
Finally, the map is scaled, axes are set off, the result is saved in the PNG file and shown in the separate window:

```python
ax.autoscale()
ax.set_axis_off()
plt.tight_layout(pad=0)
plt.savefig("tashkent_yellow_roads_minimal_linecollection.png", dpi=300, facecolor=fig.get_facecolor(),
            bbox_inches="tight", pad_inches=0)
plt.show()

```

    After I created this map, I started looking for the ways in which it could serve me in the future. Unfortunately, air pollution has become such a terrible element of our everyday life that many services, such as IQAir, ranked our city as the most polluted one: we even surpassed New Delhi! I don't like this situation, though, as I have an allergy which has intensified over the last 


