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

```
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

```
def compute_linewidth(row):
    h = row.get("highway", None)
    if h is None:
        return 0.25
    ht = get_primary_highway_type(h)
    return width_map.get(ht, 0.25)

edges_gdf["lw"] = edges_gdf.apply(compute_linewidth, axis=1)

```





